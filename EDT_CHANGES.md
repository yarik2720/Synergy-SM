# EDT changes relative to official Synergy

This document describes the current cumulative differences between Synergy-SM and the original Synergy EDTs. It is intended for map developers reviewing fixes for possible upstream integration.

- Official baseline: `official` (`852a69d`, Synergy 26.12.1).
- Initial audit: `master` (`9eefcd8`), 2026-12-21.
- Scope: `maps/*.edt`. Of 106 official EDTs, 97 are modified, six are omitted and three are identical. There are no additional EDT files.
- The descriptions reflect configured entity changes and their intended effects. In-game verification is required to establish their actual behavior across Synergy versions, player counts and game modes.

Each map name links to the corresponding EDT. The **Key entities / search terms** column identifies targetnames, relevant I/O references or coordinates to search for within that file. These references remain useful when lines move during later edits. To inspect the full implementation of any entry, run `git diff official -- maps/<map_name>.edt` from the Synergy-SM checkout. The baseline includes fixes already present in official Synergy, so earlier release notes may contain changes that are now upstream.

## Shared changes

- **Vehicles:** Separate player checkpoints from vehicle spawning on several airboat maps. Expand respawnable vehicle availability using `info_vehicle_spawn`, player-count tiers, vehicle ownership and spawn controls. Airboat tiers commonly use thresholds of 10 and 20 players, and coast vehicle tiers commonly use 10 and 16. Additional vehicles include multiplayer trucks and Elite Jeeps where configured. Many spawn areas use class filters and damage triggers to discourage players from obstructing vehicle creation.
- **Cooperative progression:** Add checkpoints, regrouping teleports, blocking brushes and push/hurt triggers at places where players can rush ahead, fall behind or disrupt scripted events. Update transition wall solidity (`solid 6`) across multiple maps.
- **NPC scripting:** Add safeguards for Alyx, Barney, Vortigaunts and other mission-critical NPCs, including teleports, damage filters and sequence fallbacks where needed.
- **Networking and stability:** Freeze selected ragdolls, replace some ragdoll vehicles with physics props, limit problematic NPC or projectile spawning, and add breakable-entity workarounds for lag-compensation issues.
- **Antlion Guard balancing:** Comment out map-specific health, charge and shove overrides on applicable maps so server skill settings can control them. Some maps retain separate Vintage restoration logic.
- **Mission failure and credits:** Replace selected old mission-failure messages with explicit HUD messages. Adjust the campaign-ending sequence on selected maps.
- **Intro cameras:** Rebind waiting cameras for late joins and respawns in `d1_trainstation_01`, `ep1_citadel_00` and `ep2_outland_01`. Brief flickering for other players during rebinding remains a known limitation.

## Half-Life 2

### Point Insertion and A Red Letter Day

| Map | Changes relative to official | Key entities / search terms |
| --- | --- | --- |
| [`d1_trainstation_01`](maps/d1_trainstation_01.edt) | Rework waiting camera and rebind it when players enter the initial spawn area. Regroup everyone inside the train after the G-Man scene and reset FOV. Update checkpoints after the scene, Barney's room and storage room, and adjust citizen-queue handling. Remove HL2U client-command entities. | `syn_intro_camera_rebind`, `modi_teleport_into_train` |
| [`d1_trainstation_03`](maps/d1_trainstation_03.edt) | Use a 50% coop threshold, relocate the raid regrouping trigger and destination, play the unused track "Miscount Detected" during the raid, and add a checkpoint safeguard for deaths after the door closes. | `syn_wait02_coop_target`, `song25_Teleporter` |
| [`d1_trainstation_04`](maps/d1_trainstation_04.edt) | Supply the door-bracing citizen and door prop on a new game, improve zoom reset and hook existing fade/blackout events for player teleports. Add a push restriction. | `citizen_DoorBracer`, `door_bracerProp` |
| [`d1_trainstation_05`](maps/d1_trainstation_05.edt) | Add a destination behind the lab door and a `teleporter_blowfuse_R1` relay that closes the door, enables the coop trigger and teleports players outside it into the lab. | `syn_teleport_behind_lab_door`, `trav_coop_labdoor` |
| [`d1_trainstation_06`](maps/d1_trainstation_06.edt) | Relocate the initial coop spawn and add push triggers to prevent players rushing ahead before receiving the crowbar. | `-9836 -3235 497` |

### Route Kanal and Water Hazard

| Map | Changes relative to official | Key entities / search terms |
| --- | --- | --- |
| [`d1_canals_01`](maps/d1_canals_01.edt) | Break and remove obstructing props from moving trains, including the first train's low ladder area. Add a hurt trigger against a route skip. | `2603.48 14864 392`, `push_test` |
| [`d1_canals_01a`](maps/d1_canals_01a.edt) | Disable motion of ragdolls ten seconds after map spawn to reduce physics/network activity. | `prop_ragdoll,DisableMotion` |
| [`d1_canals_02`](maps/d1_canals_02.edt) | Add three anti-skip hurt triggers. | `trav_antiskip_push` |
| [`d1_canals_03`](maps/d1_canals_03.edt) | Rework HL2U-specific branching, spawn points, backward transition, fog, weapon distribution and checkpoints. Remove original new-game item spawners, open area portals, adjust fall-damage immunity and coop regrouping for the alternate layout. | `syn_spawnpointu_1`, `syn_hl2uact` |
| [`d1_canals_05`](maps/d1_canals_05.edt) | Expand airboat spawning using player-count tiers and protect the spawn area from obstruction. | `syn_vehiclespawn_1_med`, `modi_spawn_antiblock` |
| [`d1_canals_06`](maps/d1_canals_06.edt) | Split player and airboat spawns, expand vehicle capacity at checkpoints, teleport players on entry, remove the specified hurt trigger and block a wall skip with push/physical barriers. | `syn_spawn_player_2`, `syn_moreplayers`, `syn_antirush_wall` |
| [`d1_canals_07`](maps/d1_canals_07.edt) | Separate player and vehicle spawns, add checkpoints and extra airboats around the gate/route progression, regroup players on entry and protect vehicle spawning. | `syn_spawn_player_3`, `syn_spawn_vehicle_3`, `modi_spawn_antiblock` |
| [`d1_canals_08`](maps/d1_canals_08.edt) | Add tiered airboats, entry regrouping and vehicle spawn protection. | `syn_spawn_vehicle_1_med`, `syn_spawn_teleport` |
| [`d1_canals_09`](maps/d1_canals_09.edt) | Relocate the initial player spawn and coop barrier/light, mark the map as a vehicle map, add airboat tiers and a later checkpoint/spawn, and protect vehicle creation. | `syn_spawn_player_1`, `syn_moreplayers` |
| [`d1_canals_10`](maps/d1_canals_10.edt) | Remove redundant original new-game equipment spawners, separate and relocate player/vehicle spawns, add tiered airboats at multiple checkpoints and protect their spawn area. | `global_newgame_spawner_suit`, `syn_moreplayers`, `modi_spawn_antiblock` |
| [`d1_canals_11`](maps/d1_canals_11.edt) | Add tiered airboats and spawn protection, remove the acidic hurt trigger at entry, add anti-block logic for the ramp/gate progression, adjust airboat gun enabling and add a Desert Eagle pickup. | `modi_antiblock_push` |
| [`d1_canals_12`](maps/d1_canals_12.edt) | Expand airboat spawns at the start and later checkpoints, with tiered capacity and obstruction protection. | `syn_spawn_vehicle_1_med`, `syn_moreplayers` |
| [`d1_canals_13`](maps/d1_canals_13.edt) | Add tiered airboats and an entry teleport, restore helicopter health to 5600 through mode-dependent relay logic, and restrict `trigger_killcrows` to `npc_crow` to protect other NPCs. | `syn_helicopter_resethealth`, `trigger_killcrows` |

### Black Mesa East and Ravenholm

| Map | Changes relative to official | Key entities / search terms |
| --- | --- | --- |
| [`d1_eli_01`](maps/d1_eli_01.edt) | Remove redundant new-game item spawners, use a dedicated airboat spawner, remove triggers that can block Alyx's tour and correct the NPC damage-filter reference. | `trigger_alyxtour03b`, `syn_dfilter_null` |
| [`d1_eli_02`](maps/d1_eli_02.edt) | Delete ragdolls to reduce network use, change physics interaction with scrapyard furniture, and add a physics clip at the displacement hole. | `syn_blockdisplacement`, `rock_ball`, `scrapyard_Dumpster` |
| [`d1_town_01`](maps/d1_town_01.edt) | Add HL2U-specific progression and checkpoints, remove original spawn/item entities, adjust the music trigger and lock trap controls after use. Add anti-skip logic for the puzzle. | `syn_hl2def`, `start_musicdelay` |
| [`d1_town_01a`](maps/d1_town_01a.edt) | Lock the entry door after closing, add HL2U-specific checkpoint/setup logic and an exit coop/push restriction. | `syn_spawn_player_1u`, `syn_hl2defsetup` |
| [`d1_town_02`](maps/d1_town_02.edt) | Add a checkpoint after the tram lever, prevent tram/elevator skips, adjust backtracking and hurt-trigger handling, and update lift-button outputs to work with different map layouts. Expand churchyard coop handling and suppress nearby zombie farming at the lift. | `freight_lift_button_2` |
| [`d1_town_02a`](maps/d1_town_02a.edt) | Increase graveyard zombie and fast-zombie counts, add anti-skip push/hurt triggers and adjust Father Grigori's behavior near players. | `graveyard_zombie_maker`, `graveyard_fz_counter_1` |
| [`d1_town_03`](maps/d1_town_03.edt) | Remove `push_preventor` once the required players have entered the coop trigger. | `push_preventor` |
| [`d1_town_04`](maps/d1_town_04.edt) | Replace existing autosaves with one at the lower lift before the minecart section to avoid saving during falls. Re-enable the Vintage G-Man sequence. | `cust_save`, `syn_vint_trav_gman` |
| [`d1_town_05`](maps/d1_town_05.edt) | Allow Combine waves to spawn when visible and only as needed for progression, fix overlapping music, limit warehouse anti-rush to 20 seconds, block escape routes and revise the coast transition and landmark. Remove original equipment spawners. | `warehouse_deadcombine_counter`, `syn_warehouse_rush` |

### Highway 17 and Sandtraps

| Map | Changes relative to official | Key entities / search terms |
| --- | --- | --- |
| [`d2_coast_01`](maps/d2_coast_01.edt) | Expand jeep/truck vehicle capacity with spawn counters, player-count logic and obstruction protection. | `syn_spawn_vehicle_1_med`, `modi_spawn_antiblock` |
| [`d2_coast_03`](maps/d2_coast_03.edt) | Expand vehicle spawning, including Elite Jeeps and trucks, with multiple counters, player-count tiers and anti-block triggers. | `syn_spawn_vehicle_1_med`, `jeep_elite.txt` |
| [`d2_coast_04`](maps/d2_coast_04.edt) | Add Elite Jeeps and expanded vehicle spawns, including post-jump protection. Restore ragdoll cleanup/freeze logic, block wall climbing, replace problematic cars and warn players that a vehicle is needed after the crane. | `syn_carreq_push`, `syn_carreq_alert` |
| [`d2_coast_05`](maps/d2_coast_05.edt) | Expand jeep/truck spawning with counters, player-count tiers and spawn obstruction protection. | `syn_spawn_vehicle_1_med`, `modi_spawn_antiblock` |
| [`d2_coast_07`](maps/d2_coast_07.edt) | Expand vehicle capacity and protect spawns. Extend the hurt barrier against jumping the bridge field and add logic to disable it when the field is off. Apply the gate-open global state from coast_08 to disable bridge damage and update lamps when returning. Revise changelevel/landmark handling for Anniversary layouts. | `syn_antiskip_hurt`, `bridge_gate_open`, `synreturnchangelevel` |
| [`d2_coast_08`](maps/d2_coast_08.edt) | Add anti-skip protection at the end of the map, use the `return_trip_autosave` brush selector for the return changelevel, and remove an unmatched trigger deletion. | `modi_antiskip_ending` |
| [`d2_coast_09`](maps/d2_coast_09.edt) | Expand vehicle spawning and protect spawn points, adjust fog for newly spawned players, add crossbow bolts and move autosave activation to a one-shot trigger. | `syn_spawn_vehicle_2_med`, `modi_spawn_antiblock` |
| [`d2_coast_10`](maps/d2_coast_10.edt) | Protect the dropship, reduce lighthouse wait time, revise Combine template/spawning logic, and prevent the post-lighthouse trigger from firing until the secret door opens. Disable the anti-rush hurt restriction when the secret door opens. | `afterlighthouse`, `syn_antirusher_hurt` |
| [`d2_coast_11`](maps/d2_coast_11.edt) | Remove local Guard skill overrides and add Vintage health restoration. Remove the harpoon to prevent premature Guard death, add anti-skip protection, Vortigaunt-death recovery and a fallback gate button for broken bugbait. Revise backward changelevel handling. | `syn_vint_reset`, `syn_restorevint` |
| [`d2_coast_12`](maps/d2_coast_12.edt) | Restore and restructure additional Combine assault waves and scale their spawn limits with difficulty, including Vintage changes. | `syn_vint_trav_tmaker_combine1`, `syn_vint_trav_tmaker_combine3` |

### Nova Prospekt and Entanglement

| Map | Changes relative to official | Key entities / search terms |
| --- | --- | --- |
| [`d2_prison_01`](maps/d2_prison_01.edt) | Remove the original player start, add an end checkpoint and regrouping after the rockfall. Preserve a path for antirush-disabled mode through the original collapse trigger. | `syn_defaulttrig`, `syn_defaultend` |
| [`d2_prison_02`](maps/d2_prison_02.edt) | Increase shotgun/crossbow ammunition in the equipment definition and make the Freeman-spotted announcement play once. | `overwatch_freeman_spotted`, `double_doors` |
| [`d2_prison_03`](maps/d2_prison_03.edt) | Remove active Guard skill overrides and add a barrier against jumping over the vent restriction. | `syn_antirush_nowall` |
| [`d2_prison_04`](maps/d2_prison_04.edt) | Set the transition wall's solidity to 6. | `syn_antirush_wall` |
| [`d2_prison_05`](maps/d2_prison_05.edt) | Remove active Guard skill overrides, add checkpoints before the Guard and after the crusher wall, replace the end-of-wall coop wait with a relay that teleports and respawns players, and add difficulty-dependent crushable/ledge props for groups. | `end_waitingroom`, `syn_vint_crushables_killer` |
| [`d2_prison_06`](maps/d2_prison_06.edt) | Increase ammunition, restore an Alyx dialogue fallback, add checkpoints and teleports around the Eli scene and elevator, move a door to avoid obstruction and restore normal door behavior. Update Alyx-death message and wall solidity. | `lcs_np_cell01b` |
| [`d2_prison_07`](maps/d2_prison_07.edt) | Add anti-backtracking/spawn-kill push logic, relocate a manhack maker while retaining its normal flags, correct Combine wave accounting and stuck soldiers, add assault music and update wall solidity. | `maker_croom2_manhack_1`, `maker_combine_room5_upper_3` |
| [`d2_prison_08`](maps/d2_prison_08.edt) | Disable the backward transition, revise Alyx's new-game spawn, add ambush autosave and failure/reload handling, adjust ammo and checkpoints, add spawn-kill barriers and apply a breakable lag-compensation workaround. | `spawn_alyx`, `loadsaved_alyx_died` |

### Anticitizen One and Follow Freeman!

| Map | Changes relative to official | Key entities / search terms |
| --- | --- | --- |
| [`d3_c17_01`](maps/d3_c17_01.edt) | Add a solid transition barrier at the working teleport to prevent overjumping it. | `-7500 -1215 100` |
| [`d3_c17_02`](maps/d3_c17_02.edt) | Increase shotgun, AR2 and crossbow ammunition. Start Dog's exit sequence automatically four seconds after map spawn. | `ss_dog_KLabExit` |
| [`d3_c17_03`](maps/d3_c17_03.edt) | End-of-file newline only. | — |
| [`d3_c17_04`](maps/d3_c17_04.edt) | Delete the old no-return clip and reposition/reorient the solid transition wall. | `nogoingback_clipbrush`, `syn_antirush_wall` |
| [`d3_c17_05`](maps/d3_c17_05.edt) | Set transition wall solidity to 6. | `syn_antirush_wall` |
| [`d3_c17_06a`](maps/d3_c17_06a.edt) | Correct the Demoman checkpoint coordinates and set transition wall solidity to 6. | `trav_checkpoint_demoman`, `syn_antirush_wall` |
| [`d3_c17_06b`](maps/d3_c17_06b.edt) | Replace a look trigger with a 50% coop trigger, adjust plank/winch controls to prevent closing the bridge prematurely, add anti-skip push triggers and update wall solidity. | `plank_1_rl_1`, `syn_buttonfor_wench_2_lever_1` |
| [`d3_c17_07`](maps/d3_c17_07.edt) | Disable the backward transition, update Alyx's failure message, prevent rushing before her door-break sequence and add rooftop anti-skip/spawn-kill restrictions. Update wall solidity. | `alyx_doorbreak_seq`, `syn_gameover_message` |
| [`d3_c17_08`](maps/d3_c17_08.edt) | Delete selected wooden boards near manhacks to avoid client crashes, revise crane unlock timing including antirush-disabled mode, fix the catwalk grenade sequence and update wall solidity. | `ambush_soldier_1_ss_1`, `syn_antirush_disablerelay` |
| [`d3_c17_09`](maps/d3_c17_09.edt) | Increase shotgun/AR2 ammunition, add a hurt trigger that is removed when Barney completes his sequence, and update wall solidity. | `modi_antijump_trap` |
| [`d3_c17_10a`](maps/d3_c17_10a.edt) | Replace the entry wall with a push restriction so rebels can pass, teleport Barney if necessary, remove anti-rush plug restrictions, restrict a door trigger to players, replace a ragdoll car and update the Barney-death message and later wall. | `syn_teleport_barney01` |
| [`d3_c17_10b`](maps/d3_c17_10b.edt) | Add a checkpoint and push restriction in Barney's trap, revise laser/turret trap handling and update the Barney-death message. | `syn_antirush_trap` |
| [`d3_c17_11`](maps/d3_c17_11.edt) | Add anti-skip logic around the dropship door and skybridge, adjust breakable spawnflags for lag compensation, and update wall solidity. | `modi_antiskip_push_dropshipdoor` |
| [`d3_c17_12`](maps/d3_c17_12.edt) | Set transition wall solidity to 6. | `syn_antirush_wall` |
| [`d3_c17_12b`](maps/d3_c17_12b.edt) | Set transition wall solidity to 6. | `syn_antirush_wall` |
| [`d3_c17_13`](maps/d3_c17_13.edt) | Change the citizen storytelling scene, replace ragdoll cars and move a stuck physics car, add a checkpoint and regrouping before the Strider wall sequence, restrict rushing past the battle and include the Nocona Strider-progression fix (Synergy issue #6). | `syn_cooptarg_02`, `strider1` |

### Our Benefactors and Dark Energy

| Map | Changes relative to official | Key entities / search terms |
| --- | --- | --- |
| [`d3_citadel_01`](maps/d3_citadel_01.edt) | Prevent players from entering the upper pod. | `upperpod*_vehicle` |
| [`d3_citadel_02`](maps/d3_citadel_02.edt) | Allow repeated pod entry and trigger the final pod exit/checkpoint from the pod track event with delayed unlocking, opening, ejection and player teleportation. | `track_dump`, `pod_player52` |
| [`d3_citadel_03`](maps/d3_citadel_03.edt) | End-of-file newline only. | — |
| [`d3_citadel_04`](maps/d3_citadel_04.edt) | Add hurt triggers to prevent skipping the map. | `272 832 4192` |
| [`d3_citadel_05`](maps/d3_citadel_05.edt) | Add commented-out pod-entry/locking experiments. No active entity change. | `playerpod1_trigger` |
| [`d3_breen_01`](maps/d3_breen_01.edt) | Remove the specified teleport-chamber trigger to address spectator HUD issues, break props blocking the digger and enable its damage during the sequence. Make measurement targets network-visible for camera tracking and add an Episode One transition from the Lamarr ending sequence. | `train_digger2_damage`, `target_measure_player`, `SS_lamarr` |

## Half-Life 2: Episode One

### Undue Alarm and Direct Intervention

| Map | Changes relative to official | Key entities / search terms |
| --- | --- | --- |
| [`ep1_citadel_00`](maps/ep1_citadel_00.edt) | Rework the waiting camera overlooking the Citadel and late-player rebind/cleanup, update spawn/checkpoint timing, adjust Alyx's path and hop-down trigger, protect progression and correct explosion sprite placement. Revise the van ride so its end cannot precede Alyx's exit. | `syn_intro_camera_rebind`, `modi_counter_vanride_end01_resume` |
| [`ep1_citadel_01`](maps/ep1_citadel_01.edt) | Recreate vortex particles, add checkpoints before key encounters and teleports to recover Alyx and gather players in the stalker room. Prevent player falls from interrupting Alyx's scenes, revise rollermine training door/charge handling and prevent skips. | `syn_teleport_alyx_cit01`, `door_rollertraining` |
| [`ep1_citadel_02`](maps/ep1_citadel_02.edt) | Disable the backward transition, regroup players and teleport Alyx before the dropship scene, and limit energy-ball spawning to avoid edict exhaustion. | `syn_teleport_alyx_cit02` |
| [`ep1_citadel_02b`](maps/ep1_citadel_02b.edt) | Disable the backward transition, remove the entry door that can trap players, add elevator and post-elevator checkpoints, delay autosaves, prevent elevator skips and teleport Alyx onto the lift and into the exit area. | `trigger_tpalyx`, `syn_teleport_alyx_end` |
| [`ep1_citadel_03`](maps/ep1_citadel_03.edt) | Revise checkpoints and teleports around cameras/core hazards, reduce glow sizes, disable the backward transition, add safeguards for the reactor socket counter and ball timer, and protect Alyx during the Mossman scene. | `trigger_socket_5`, `timer_ball_tube1nodisable` |
| [`ep1_citadel_04`](maps/ep1_citadel_04.edt) | Prevent Alyx from yielding to players, teleport her into the airlock for larger groups, revise the reinforcement counter/rollermine cleanup and recover her if she fails to leave the train. Disable the backward transition. | `syn_alyx_teleporter_coop`, `counter_reinforcementsdead` |

### Lowlife, Urban Flight and Exit 17

| Map | Changes relative to official | Key entities / search terms |
| --- | --- | --- |
| [`ep1_c17_00`](maps/ep1_c17_00.edt) | Disable the stalker sequence carried from the previous map, add anti-skip and player/Alyx teleports, set checkpoints before the Zombine scene and automate the gate wheel. | `sc_alyx_zombineIntro`, `gate3_wheel` |
| [`ep1_c17_00a`](maps/ep1_c17_00a.edt) | Disable the backward transition, automate the exit valve, protect Alyx to avoid elevator failures, remove problematic clips, prevent early power/scene interference and regroup players and Alyx in the elevator/water room. | `trigger_elevator_alyx`, `gate2_wheel` |
| [`ep1_c17_01`](maps/ep1_c17_01.edt) | Add post-puzzle checkpoint and crank locking fixes, prevent ceiling collapse from shooting and increase fire damage to block skipping. Add antlion-spawn/scene completion fallback and a physics clip at the Combine gate. | `button_crank_a`, `spawner_ants_chaseAlyx` |
| [`ep1_c17_02`](maps/ep1_c17_02.edt) | Remove local Guard health overrides, teleport Alyx into the Combine room if blocked, restrict turret use, revise antlion/Guard spawning, freeze cars blocking holes and shorten the delay after the Guard dies. | `antlion_guard`, `alyx_turret_trigger` |
| [`ep1_c17_02a`](maps/ep1_c17_02a.edt) | Remove redundant new-game entities and disable the backward transition, teleport the team to the gunship battle and supply RPGs, freeze the defeated gunship ragdoll, add a shotgun-scene fallback and regroup players for the water puzzle. | `skip_shotgun_pickup`, `trav_teleport_2` |
| [`ep1_c17_02b`](maps/ep1_c17_02b.edt) | Prevent skipping the entire section or rushing Barney's crowbar scene and disable the anti-stuck push when the front door fully opens. | `trav_antistuck_push`, `ss_barney_TossCrowBar` |
| [`ep1_c17_05`](maps/ep1_c17_05.edt) | Add a Barney-meeting checkpoint, accelerate Combine waves, script citizens to proceed automatically, and add a 500-second evacuation completion fallback with duplicate-assault protection. | `modi_citizens_complete`, `modi_citizens_proceed_1` |
| [`ep1_c17_06`](maps/ep1_c17_06.edt) | Add a checkpoint and regrouping, prevent escape, revise the Strider encounter for early kills and add a container-explosion fallback. Adjust credits/end-of-game handling. | `modi_container_failsafe_exploder` |

## Half-Life 2: Episode Two

| Map | Changes relative to official | Key entities / search terms |
| --- | --- | --- |
| [`ep2_outland_01`](maps/ep2_outland_01.edt) | Reposition and rebind the intro camera, keep respawning players in the starting train, and delay original train events until the intro finishes. Protect scripted vehicle use, regroup players/Alyx at the communication center and restore the 50% coop exit wait. Replace the official custom wire-scene recreation with a delayed wire-setup output and add route-skip restrictions. | `syn_intro_camera_rebind`, `syn_intro_return`, `syn_forcevehicle` |
| [`ep2_outland_02`](maps/ep2_outland_02.edt) | Remove local Guard health override, add extra Guards based on player count, remove hoppers for larger groups, reset the zoom after G-Man's scene and adjust Alyx's elevator scene. | `syn_vint_moreplayers_guards`, `syn_vint_moreplayers_hoppers` |
| [`ep2_outland_03`](maps/ep2_outland_03.edt) | Add a Vortigaunt elevator/position fallback, freeze arena ragdolls, speed up generator activation, increase gate mass and add a barrel for stuck gates. Scale platform counterweight behavior with player count and use a coop trigger. | `syn_vorttp`, `platform_2_counterweight_1_override` |
| [`ep2_outland_04`](maps/ep2_outland_04.edt) | Remove local Guard health override, keep the fan rotating, add cave/Guardian checkpoints and teleports, prevent props/weapons blocking the elevator and protect players from elevator-related failures. | `syn_elevator_fall`, `syn_modi_elevator_clip` |
| [`ep2_outland_05`](maps/ep2_outland_05.edt) | Remove local Guard health/damage overrides, add a battle checkpoint and start the Guard encounter when players reach the battle area. | `spawn_guard2_rl` |
| [`ep2_outland_06`](maps/ep2_outland_06.edt) | Add warehouse checkpoint and regrouping, replace the lost-jeep failure notice, make sniper Alyx invulnerable, freeze ragdolls, revise roof/bridge anti-skip barriers and restore warehouse teleport handling. | `syn_clip_player_bridge`, `alyx_sniper` |
| [`ep2_outland_06a`](maps/ep2_outland_06a.edt) | Expand vehicle spawns, allow Hunters to spawn while visible, add anti-skip hurt triggers, and teleport Alyx and the Jalopy into the transition before seating Alyx in the car. | `syn_teleport_jeep_end_06a` |
| [`ep2_outland_07`](maps/ep2_outland_07.edt) | Expand vehicle availability with tiered spawns, block out-of-bounds driving/backtracking and escaping the Advisor scene, force players back into the scripted vehicle during the scene, and transfer Alyx/Jalopy at the exit. | `syn_forcevehicle`, `ss_advisor_start` |
| [`ep2_outland_08`](maps/ep2_outland_08.edt) | Expand vehicle spawns, add anti-rush pushes and a failure message, protect the final gate-operating rebel, break falling tower props and correct breakable materials. | `syn_explode_tower_props`, `npc_citizen_opengate` |
| [`ep2_outland_09`](maps/ep2_outland_09.edt) | Expand vehicle spawns, add push/hurt anti-skip protection and transfer Alyx/Jalopy at the exit. Clarify the existing gate operator fallback comment. | `syn_teleport_jeep_end_09` |
| [`ep2_outland_10`](maps/ep2_outland_10.edt) | Expand vehicle spawns, add a timed shield-disabling fallback, regroup Alyx/Jalopy and players during the ambush, restrict premature driving, and transfer Alyx/Jalopy at the exit. | `syn_shield_disable_failsafe`, `syn_teleport_jeep_end_10` |
| [`ep2_outland_10a`](maps/ep2_outland_10a.edt) | Relocate and expand vehicle spawns, remove the old extra van, enable vehicle-map mode after Dog's gate scene, teleport Alyx/Jalopy and use a 50% coop trigger to transfer Alyx at the exit. | `synvehiclemap`, `syn_teleport_alyx_end` |
| [`ep2_outland_11`](maps/ep2_outland_11.edt) | Change `func_breakable` spawnflags at the specified origin as a workaround for lag-compensation teleportation while shooting. | `2035 -9673 -1347` |
| [`ep2_outland_11b`](maps/ep2_outland_11b.edt) | Add training completion fallbacks at 60 and 120 seconds, use a 50% coop exit trigger and enable/trigger the transition even if the courtyard door is blocked. | `magnusson_courtyard_exitdoor`, `level_exit_relay` |
| [`ep2_outland_12`](maps/ep2_outland_12.edt) | Expand vehicle spawns and adjust Alyx's victory follow/lead behavior. Use a 50% coop trigger to move Alyx into the transition. | `syn_teleport_alyx_end` |
| [`ep2_outland_12a`](maps/ep2_outland_12a.edt) | Revise elevator checkpoints and teleport destinations, add a Vintage G-Man appearance referencing Half-Life: Alyx, restore the credits entity and update credits/end-of-game timing. | `syn_vint_modi_gman_1`, `credits` |

## Other EDT differences

The following original templates are omitted from Synergy-SM. These are file-level omissions, so the game can use its own official templates when available. The links open the original files at the audited official revision.

- [`d1_overboard_01`](https://github.com/yarik2720/Synergy-SM/blob/852a69d630c71b584da1abbcda5e3750c74ad616/maps/d1_overboard_01.edt)
- [`d1_trainstation_05_d_start_f`](https://github.com/yarik2720/Synergy-SM/blob/852a69d630c71b584da1abbcda5e3750c74ad616/maps/d1_trainstation_05_d_start_f.edt)
- [`d1_trainstation_06_d_ending_f`](https://github.com/yarik2720/Synergy-SM/blob/852a69d630c71b584da1abbcda5e3750c74ad616/maps/d1_trainstation_06_d_ending_f.edt)
- [`d1_wakeupcall_02`](https://github.com/yarik2720/Synergy-SM/blob/852a69d630c71b584da1abbcda5e3750c74ad616/maps/d1_wakeupcall_02.edt)
- [`d2_breakout_03`](https://github.com/yarik2720/Synergy-SM/blob/852a69d630c71b584da1abbcda5e3750c74ad616/maps/d2_breakout_03.edt)
- [`d2_lostcoast`](https://github.com/yarik2720/Synergy-SM/blob/852a69d630c71b584da1abbcda5e3750c74ad616/maps/d2_lostcoast.edt)

Identical to the official baseline: [`d1_trainstation_02`](maps/d1_trainstation_02.edt), [`ep2_outland_01a`](maps/ep2_outland_01a.edt), [`ep2_outland_11a`](maps/ep2_outland_11a.edt).

## Maintenance

Update this document in the same change whenever an EDT is added, edited, removed, or merged from official Synergy. Compare the resulting files directly against `official` (including local edits) and revise the relevant map entries to describe the remaining cumulative differences. Remove changes that have been reverted or integrated upstream, update shared patterns and file coverage where applicable, and record the official baseline revision when it changes. Keep links and search terms current, including the original-file links for omitted EDTs. Prefer entity names and specific selectors for navigation. Distinguish active configuration from comments and keep runtime limitations explicit.

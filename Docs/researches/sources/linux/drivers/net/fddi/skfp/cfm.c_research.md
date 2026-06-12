# Research: sources/linux/drivers/net/fddi/skfp/cfm.c

## Purpose
This file implements SMT Configuration Management (CFM) for the SysKonnect FDDI driver. It decides whether the station is isolated, wrapped on A/B/S, or passing through, then programs the PHY mux and updates SMT MIB path/status fields. The implementation is hardware independent except for the final `config_mux()` call.

## Important APIs/Data Structures
Public entry points are `cfm_init()`, `cfm()`, `all_selection_criteria()`, `cfm_get_mac_input()`, `cfm_get_mac_output()`, and `cem_build_path()`. The state is stored primarily in `smc->mib.fddiSMTCF_State`, per-port `struct s_phy` fields such as `cf_join`, `cf_loop`, `wc_flag`, `pc_mode`, `scrub`, and `cem_pst`, plus RMT flags `smc->r.rm_join` and `smc->r.rm_loop`.

The local `cf_to_ptype[]` table maps CFM states to the MAC downstream port type. `path_iso`, `path_wrap_a`, `path_wrap_b`, `path_thru`, `path_wrap_s`, and `path_iso_s` are compact path descriptor templates returned by `cem_build_path()`.

## Control Flow
`cfm_init()` resets the station to `SC0_ISOLATED`, clears join/loop flags, and puts both CEM private port states down. `cfm()` first recalculates withhold connection flags through `all_selection_criteria()`, updates dual-homing private CEM state through `cem_priv_state()`, then repeatedly invokes `cfm_fsm()` until no state change occurs.

`cfm_fsm()` uses action states marked by `AFLAG`: entering a state performs MIB updates, mux programming, RMT event queueing, and action cleanup. The isolated state can move to SAS wrap, wrap A, or wrap B based on PCM join/loop flags. Wrap states can fall back to isolated, switch to the other wrap, or enter through modes when both ports are active peers. Through states move back to wrap when a port is withheld or no longer joined. After stabilization, `cfm()` updates peer-wrap SRF condition state and the MAC downstream port type, then calls `cfm_state_change()`.

## Dependencies
The file depends on `h/types.h`, `h/fddi.h`, `h/smc.h`, and `h/smtstate.h`. It calls `queue_event()`, `config_mux()`, `smt_srf_event()`, and `cfm_state_change()`, and uses event/state constants from `cmtdef.h` and `smtstate.h`.

## Integration Points
PCM changes drive CFM through `CF_JOIN_*` and `CF_LOOP_*` events. RMT receives `RM_JOIN` or `RM_LOOP` events after the path is configured. Hardware mux control is delegated to the FORMAC/PLC layer through `config_mux()`. SMT parameter builders call `cem_build_path()` to describe the current path configuration.

## Risks
The state values are used directly as indexes into `cfm_states[]` and `cf_to_ptype[]`; any future enum change must preserve table coverage. CEM private hold logic only runs for DAS and assumes A/B port numbering. `cem_build_path()` accepts `path_index` but ignores it, so callers expecting secondary-path descriptors would get the current primary-centric template. The file intentionally suppresses MAC path-change events because the MAC is treated as hard-wired to the primary path.

## Test/Build Signals
Build coverage requires the SKFP driver headers and the default two-PHY configuration. Runtime validation should exercise SAS wrap, DAS wrap A/B, through A/B, withhold transitions, CEM hold/restart behavior, peer-wrap SRF reporting, `cfm_get_mac_input()`/`cfm_get_mac_output()` mapping, and generated path descriptors for isolated, wrap, and through states.

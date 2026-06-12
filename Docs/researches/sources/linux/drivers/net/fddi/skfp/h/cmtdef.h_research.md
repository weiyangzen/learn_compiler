# Research: sources/linux/drivers/net/fddi/skfp/h/cmtdef.h

## Purpose
This header defines core CMT/SMT constants, event numbers, timer units, state IDs, debug macros, shared protocol structures, and function prototypes used by the SKFP FDDI station-management modules.

## Important APIs/Data Structures
Major definitions include `NUMPHYS`, `NUMMACS`, `NUMPATHS`, port indexes `PA`/`PB`/`PS`, PHY types `TA`/`TB`/`TS`/`TM`, event classes `EVENT_ECM` through `EVENT_PCM`, event token helpers `EV_TOKEN()`, `EV_T_CLASS()`, and `EV_T_EVENT()`, and event values for ECM, CFM, PCM, RMT, and SMT.

The header defines policy bits, PCM modes, path-test states, duplicate-address states, bypass commands, mux commands, MAC control commands, entity-bit helpers, resource/path tags, CFM state values, time conversion macros, `struct smt_timer`, `struct mac_parameter`, `struct mac_counter`, `struct s_pcon`, `struct lem_counter`, and `struct s_plc` when AMD PLC support is enabled. It also declares the main cross-module prototypes when `PROTOTYP_INC` is not used.

## Control Flow
The header itself has no runtime flow, but its constants shape dispatch throughout the driver. Events are encoded as class/event tokens for timer and queue delivery. State machines in CFM, ECM, PCM, and RMT compare directly against the numeric constants here, while hardware code uses mux and MAC-control enums to route actions.

## Dependencies
It includes `mbuf.h` and `smtstate.h` in the prototype section and assumes earlier inclusion of low-level types plus `struct s_smc` declarations from `smc.h`. Debug macros depend on either a global `debug` object or `smc->debug` under `DEBUG_BRD`.

## Integration Points
Nearly every assigned C file consumes this header indirectly through `smc.h`. `cfm.c` uses CFM states, path tags, mux values, and CFM events. `ecm.c` uses ECM events, bypass commands, path-test values, and entity bits. `fplustm.c` uses MAC control values and error codes. `ess.c` consumes prototypes for SMT frame/buffer helpers and FORMAC ESS hooks.

## Risks
Numeric state values are protocol-visible and must match SMT MIB encodings; changing them breaks MIB reporting and table indexing. `NUMPHYS` changes enable concentrator-specific code paths and alter array sizes inside `struct s_smc`. The prototype section creates a broad include dependency web, so incomplete forward declarations can cause build failures when configs change. Some debug macros reference `d_sba` or `d_ess` members only present under matching feature configs.

## Test/Build Signals
Build validation should cover default two-PHY PCI, ESS-enabled, and any concentrator variants. Tests should exercise event token encode/decode, timer delivery, state machine transitions using defined constants, and compile-time consistency of debug/prototype declarations across `DEBUG`, `ESS`, `SBA`, `TAG_MODE`, and `BOOT` combinations.

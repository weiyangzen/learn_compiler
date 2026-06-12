# Research: sources/linux/drivers/net/fddi/skfp/smtdef.c

## Purpose

This file establishes default SMT/CMT configuration and initializes the FDDI MIB portions of `struct s_smc`. It provides the baseline station, MAC, path, port, timer, threshold, and policy values used before hardware-specific initialization and live state-machine updates.

## Important APIs/Data Structures

- `smt_reset_defaults(struct s_smc *smc, int level)` resets MIB and SMT configuration values, with `level == 0` performing the broad initial reset and later levels preserving selected runtime state.
- `smt_init_mib` initializes `struct fddi_mib`, MAC attributes, path attributes, and port attributes.
- `smt_set_mac_opvalues` derives operational MAC timing values from MIB-requested values and path lower bounds.
- `smt_fixup_mib` adjusts master/non-master counts after the station attachment type is known.
- Timer and threshold macros such as `DEFAULT_TB_MIN`, `DEFAULT_T_OUT`, `DEFAULT_T_NON_OP`, `DEFAULT_LEM_ALARM`, and `MS2BCLK` encode FDDI defaults.

## Control Flow

- `smt_reset_defaults` calls `smt_init_mib`, records the software version and boot token timestamps, then fills `smc->s` with default PCM/ECM/RMT/MAC timing values and LCT thresholds.
- The initial MIB pass zeroes most of `struct s_smc` except the OS and hardware sections, then sets SMT version IDs, manufacturer/user data, station policy, MAC capabilities, path timing bounds, and port defaults.
- `smt_set_mac_opvalues` computes active TVX, T_Max, and T_Req values through `set_min_max`; a remote T_Req change triggers an AIX event.
- `smt_fixup_mib` derives `fddiSMTNonMaster_Ct` and `fddiSMTMaster_Ct` from SAS/DAS/NAC station type and optional concentrator support.

## Dependencies

- Core structures and constants from `h/types.h`, `h/fddi.h`, and `h/smc.h`.
- Runtime helpers including `smt_get_time`, `AIX_EVENT`, `smt_get_event_word`, and optional ESS/SBA initializers.
- Compile-time options such as `SLIM_SMT`, `ESS`, `SBA`, `TAG_MODE`, and `CONCENTRATOR`.
- FDDI MIB constants for paths, policies, PMD class, MAC indexes, station status, and frame status capabilities.

## Integration Points

- `skfddi.c` calls `smt_reset_defaults(smc, 0)` after hardware initialization and calls `smt_reset_defaults(smc, 1)` during close.
- `smtinit.c` runs `smt_set_mac_opvalues` and `smt_fixup_mib` after hardware/attachment information is available.
- `smt.c` reads these defaults to fill NIF/SIF parameters and to evaluate MAC error/not-copied conditions.
- PCM, ECM, RMT, and CFM state machines consume the timing fields initialized here.

## Risks

- The level-zero reset intentionally clears a large tail of `struct s_smc`; changing structure layout or preserved fields can wipe state that hardware or OS code still needs.
- FDDI times are stored as negative byte-clock values in several MIB fields; comparison logic in `set_min_max` is easy to invert incorrectly.
- Defaults are partly compile-time conditional, so behavior may change between slim, ESS/SBA, concentrator, and tag-mode builds.
- Port MIB pointers are deliberately not finalized here; initializing them in the wrong phase would conflict with `init_smt`.

## Test/Build Signals

- Build signal: all MIB constants and optional feature symbols must resolve with the selected SKFP configuration.
- Runtime signal: after probe/open, SIF responses should report coherent station version, manufacturer data, MAC/path timing, station policy, and port indexes.
- Behavioral signal: changing MIB-requested MAC timing should update operational values and produce the remote T_Req event when appropriate.
- Failure signal: invalid port counts, wrong SAS/DAS master counts, impossible timing values, or missing LEM thresholds indicate bad default initialization.

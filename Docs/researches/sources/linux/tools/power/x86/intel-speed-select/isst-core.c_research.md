# Research: sources/linux/tools/power/x86/intel-speed-select/isst-core.c

## Purpose

`isst-core.c` is the common platform abstraction layer for Intel Speed Select. It selects the active backend, validates callback availability, provides shared MSR helpers, implements cross-backend workflows for processed cTDP/PBF/FACT data, and exposes uniform wrappers for command handlers and display code.

## Important APIs and Data Structures

- Static `struct isst_platform_ops *isst_ops` stores the active backend.
- `isst_set_platform_ops()` maps API version 1 to mailbox ops and versions 2/3 to TPMI ops.
- `CHECK_CB()` validates that the active backend and callback exist before dispatching.
- `isst_send_msr_command()` issues `ISST_IF_MSR_COMMAND` through `/dev/isst_interface`.
- Wrapper APIs include `isst_get_ctdp_levels()`, `isst_get_ctdp_control()`, `isst_get_tdp_info()`, `isst_get_pwr_info()`, `isst_get_coremask_info()`, `isst_set_tdp_level()`, CLOS operations, and feature status operations.
- `isst_get_process_ctdp()` is the main aggregation routine for a full perf-profile data structure.

## Control Flow

After platform initialization, callers use `isst_*` functions rather than backend-specific functions. Simple wrappers validate the callback and immediately dispatch. More complex functions perform shared validation and multi-step work:

- `isst_get_pbf_info()` first verifies levels and PBF support before allocating the PBF CPU mask and calling backend `get_pbf_info`.
- `isst_get_fact_info()` verifies levels and FACT support before backend dispatch.
- `isst_get_process_ctdp()` retrieves global cTDP levels, validates a requested level, loops over selected levels, fills identity fields, reads control data, optionally gets PBF and FACT details, handles SKX base-config fallback, and then gathers TDP, power, core mask, bucket, and TRL data.
- `isst_get_process_ctdp_complete()` frees CPU masks allocated by the process routine.
- TRL helpers read/write MSR `0x1AD`; `isst_set_trl_from_current_tdp()` can reconstruct an MSR value from the current level's backend TRL data.

## Dependencies

The file depends on `isst.h`, `/dev/isst_interface`, Linux `isst_if` ioctl structs, backend providers from `isst-core-mbox.c` and `isst-core-tpmi.c`, topology and CPU-set helpers from `isst-config.c`, display error functions from `isst-display.c`, and platform detection helpers such as `is_skx_based_platform()`.

## Integration Points

`isst-core.c` is the stable API surface between CLI/daemon/display logic and hardware-specific backends. It integrates backend values into the common `struct isst_pkg_ctdp` tree used by `isst-display.c`, and it centralizes feature-support checks so command handlers do not duplicate backend-specific validation.

## Risks

- `CHECK_CB()` prints "Invalid ops" and exits with status 0, which can look like a successful process termination to callers.
- Some functions allocate CPU masks before backend calls; callers must invoke the matching free path to avoid leaks.
- `isst_get_process_ctdp()` may continue after per-level cTDP control failures but returns immediately on later detail failures, producing different failure semantics by stage.
- MSR TRL conversion depends on backend display-frequency multiplier units.
- The base-config SKX fallback reads TRL data directly from MSR and skips several normal fields.

## Test and Build Signals

Compile-time signals include backend ops table consistency with `struct isst_platform_ops`. Runtime smoke tests should verify API selection, read-only cTDP processing, PBF/FACT support validation errors, TRL get/set behavior, and JSON/text display after `isst_get_process_ctdp()`. Hardware and `/dev/isst_interface` are required for full execution.

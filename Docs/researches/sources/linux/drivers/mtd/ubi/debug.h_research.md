# Research: sources/linux/drivers/mtd/ubi/debug.h

## Purpose
`debug.h` is the UBI debugging and fault-injection interface shared by the UBI subsystem. It declares dump/debugfs functions implemented in `debug.c`, defines assertion and debug-print macros, enumerates fine-grained fault-injection masks, and provides inline predicates used by I/O, EBA, wear-leveling, and fastmap paths.

## Important APIs and Data Structures
- `ubi_assert()` logs a critical assertion failure with function, line, PID, and stack dump.
- `dbg_gen()`, `dbg_eba()`, `dbg_wl()`, `dbg_io()`, and `dbg_bld()` provide typed `pr_debug()` logging wrappers.
- Dump/debugfs declarations expose flash/header/volume/request dump helpers and debugfs lifecycle functions.
- Legacy random emulation helpers include `ubi_dbg_bitflip()`, `ubi_dbg_write_failure()`, `ubi_dbg_erase_failure()`, and `ubi_dbg_power_cut()`.
- Fault masks such as `MASK_POWER_CUT_EC`, `MASK_BITFLIPS`, `MASK_ECCERR`, `MASK_READ_FAILURE_*`, `MASK_WRITE_FAILURE`, `MASK_ERASE_FAILURE`, `MASK_IO_FF_*`, and `MASK_BAD_HDR_*` target specific I/O phases and symptoms.
- `ubi_dbg_is_*()` inline functions combine legacy debug flags with `CONFIG_MTD_UBI_FAULT_INJECTION` `should_fail_*()` hooks.
- `ubi_dbg_chk_io()`, `ubi_dbg_chk_gen()`, `ubi_dbg_chk_fastmap()`, and `ubi_enable_dbg_chk_fastmap()` gate optional self-checks.

## Control Flow
Most users include `ubi.h`, which includes this header and calls small inline predicates from hot paths. Without `CONFIG_MTD_UBI_FAULT_INJECTION`, the precise fault hooks compile to constant `false` macros, leaving only legacy random emulation flags active. With fault injection enabled, predicates first inspect `ubi->dbg.emulate_failures` masks and then call the corresponding `should_fail_*()` function.

Power-cut handling is layered: `ubi_dbg_is_power_cut()` checks the legacy counter-based `ubi_dbg_power_cut()` first and then the mask-driven fault-injection hook. Bitflip, write, and erase failure checks similarly combine legacy random behavior with the newer fault-injection mechanism.

## Dependencies
The header depends on `struct ubi_device`, `struct ubi_debug_info`, UBI media structures, `linux/random.h`, kernel print/debug facilities, and optional fault-injection symbols provided by `debug.c`. It assumes call sites pass a valid `ubi` pointer with initialized `ubi->dbg` state.

## Integration Points
- `debug.c` implements the non-inline functions and creates debugfs controls that mutate fields read here.
- Low-level I/O code can call read/write/erase/header fault predicates to simulate media failures.
- EBA and wear-leveling code use `ubi_assert()` and debug categories to document state transitions and catch invariant violations.
- `build.c` uses `ubi_enable_dbg_chk_fastmap()` to enable fastmap self-checking from a module parameter.

## Risks
- `ubi_assert()` reports but does not stop execution, so callers must not rely on it as an enforcement mechanism in production paths.
- Inline random failure probabilities are hard-coded and can make failures nondeterministic when legacy flags are enabled.
- Mask definitions are part of debugfs-controlled behavior; changing bit assignments would break existing fault-injection scripts.
- Because many predicates are inline, build coverage with and without `CONFIG_MTD_UBI_FAULT_INJECTION` is necessary to catch missing declarations or stale macros.

## Test/Build Signals
- Compile with fault injection enabled and disabled to verify both the external `should_fail_*()` declarations and constant-false fallbacks.
- Unit-style instrumentation can set `ubi->dbg.emulate_failures` and confirm each `ubi_dbg_is_*()` predicate targets the intended mask.
- Debug logging should be verified through dynamic debug or `pr_debug()` enablement rather than expected in normal logs.
- Fastmap debug tests should toggle `chk_fastmap` through `ubi_enable_dbg_chk_fastmap()` and debugfs and then exercise attach/update paths.

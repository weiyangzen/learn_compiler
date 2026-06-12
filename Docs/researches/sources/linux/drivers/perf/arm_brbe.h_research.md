# Research: sources/linux/drivers/perf/arm_brbe.h

## Purpose
`arm_brbe.h` is the small public helper interface between the Arm CPU PMU code and the BRBE implementation. It also provides no-op or rejecting stubs when BRBE support is not compiled in.

## Important APIs/Data Structures
The header forward-declares `struct arm_pmu`, `struct perf_branch_stack`, and `struct perf_event`. With `CONFIG_ARM64_BRBE`, it declares probe, capability, invalidate, enable, disable, event-attribute validation, and branch-stack read helpers. Without BRBE, `brbe_num_branch_records()` returns zero, enable/disable/invalidate/probe do nothing, branch attribute validation warns if called for a branch-stack event and returns false, and read-filtered-entries is empty.

## Control Flow
Including code can call the same BRBE helper names regardless of Kconfig state. The compile-time branch ensures that CPU PMU code does not need local `#ifdef` blocks around every BRBE hook. In disabled builds, attempts to validate branch-stack events fail through `brbe_branch_attr_valid()`.

## Dependencies
The header depends on `CONFIG_ARM64_BRBE` and on the caller providing the actual definitions for Arm PMU and perf structures. The disabled implementation uses `WARN_ON_ONCE()` and `has_branch_stack()`, so callers must include this header in contexts where those helpers are visible.

## Integration Points
This file is included by `arm_brbe.c` and by Arm PMU code that probes or samples BRBE. It is the ABI boundary for BRBE support inside the kernel tree subset: CPU PMU code should rely on these helpers rather than touching BRBE implementation internals.

## Risks
The fallback `brbe_read_filtered_entries()` is declared as a plain `static` function while other fallbacks are `static inline`, which is acceptable in a header but can generate an unused-function warning only if compiler settings become unusually strict. The disabled validation path warns when called with a branch-stack event, so callers should treat false as unsupported rather than trying to proceed.

## Test/Build Signals
Build signals are two-way: with `CONFIG_ARM64_BRBE`, the external definitions in `arm_brbe.c` must link; without it, callers should compile and branch-stack events should be rejected. Runtime signal in disabled builds is zero reported branch-record capacity.

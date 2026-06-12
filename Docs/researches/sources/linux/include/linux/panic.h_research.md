# Research: sources/linux/include/linux/panic.h

## Purpose
Declares kernel panic, oops, taint, and panic synchronization interfaces. It centralizes the public panic control globals and taint flag definitions used across core kernel, architecture, and diagnostic code.

## Important APIs/Data Structures
Key APIs are `panic()`, `vpanic()`, `nmi_panic()`, `check_panic_on_warn()`, `oops_enter()`, `oops_exit()`, `oops_may_print()`, `panic_try_start()`, `panic_reset()`, and panic CPU state queries. Global controls include `panic_timeout`, `panic_print`, `panic_on_oops`, `panic_on_warn`, `panic_on_taint`, and `crash_kexec_post_notifiers`. Taint constants span `TAINT_PROPRIETARY_MODULE` through `TAINT_FWCTL`; `struct taint_flag` describes display characters and text.

## Control Flow
The header does not implement panic flow, but declares the entry points used when fatal conditions occur. `set_arch_panic_timeout()` updates the timeout only if it still equals the architecture default, preserving user configuration. Taint helpers add, test, and render taint state.

## Dependencies
Includes compiler attributes, stdarg, and basic types. It references `struct pt_regs`, `atomic_t`, and lockdep reliability via `enum lockdep_ok`.

## Integration Points
Architecture fault handlers, warning paths, stack protector failure, crash-kexec code, taint users, and sysctl-backed panic controls all integrate through these declarations.

## Risks
Panic paths are non-returning or NMI-sensitive, so misuse can deadlock or suppress diagnostics. Taint flag numbering is ABI-like because it is reported externally and may be used by assembly or tooling.

## Test/Build Signals
Build signals include format checking on `panic()`/`vpanic()` and architecture code including this header. Runtime signals are panic timeout behavior, taint rendering, panic CPU arbitration, and warning-to-panic policy.

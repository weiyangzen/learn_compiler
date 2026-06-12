# Research: sources/linux/arch/xtensa/kernel/s32c1i_selftest.c

## Purpose
- Runs an early boot self-test for the Xtensa `S32C1I` atomic compare-and-swap instruction, catching unsupported or broken implementations before SMP or atomic-heavy code relies on it.

## Important APIs/Data Structures
- `probed_compare_swap()`, temporary exception handler `do_probed_exception()`, and `check_s32c1i()` registered with `early_initcall()`.

## Control Flow
- The test temporarily installs handlers for load/store-related exception causes, executes one `S32C1I` path that should not store and one that should store, and records whether the faulting PC matches the probe site.
- It validates both the register return value and the memory side effects, then panics if behavior is inconsistent or exceptions occur in unsupported ways.
- On cores without `S32C1I`, the fallback test only logs a warning rather than panicking.

## Dependencies
- Depends on trap-handler registration from `traps.h`, the exception-cause constants from `regs.h`, and early-initcall infrastructure.

## Integration Points
- Protects later atomic or SMP code by failing early on misconfigured cores or FPGA/bring-up variants lacking the needed atomic primitive.

## Risks
- This runs extremely early and temporarily rewires trap handlers, so restore ordering and probe-PC matching must stay exact.

## Test/Build Signals
- Build signal is successful compilation under both `XCHAL_HAVE_S32C1I` and fallback paths.
- Runtime signals are either a quiet pass, a clear warning on unsupported cores, or an intentional early panic on inconsistent hardware behavior.

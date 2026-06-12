# Research: sources/linux/arch/s390/kernel/reipl.S

## Purpose
This assembly file provides `store_status`, a low-level helper that saves the current CPU architectural state into lowcore/prefix-save areas and then tail-calls a supplied function. It is part of the s390 re-IPL/restart path where a precise machine snapshot is required before reboot or diagnostic handling.

## Important APIs/data structures
- Entry point `store_status` declared with `SYM_CODE_START`.
- Uses lowcore save areas such as `__LC_GPREGS_SAVE_AREA`, `__LC_CREGS_SAVE_AREA`, `__LC_AREGS_SAVE_AREA`, `__LC_FPREGS_SAVE_AREA`, and `__LC_PSW_SAVE_AREA`.
- Temporary local symbol `clkcmp` stores the clock-comparator image before copying seven bytes into lowcore.
- Uses the branch-thunk helper `GEN_BR_THUNK %r9`.

## Control flow
- The routine stores GPRs, control registers, access registers, floating-point registers, FPC, CPU timer, prefix register, clock comparator, and current PSW into lowcore save areas.
- It preserves the caller-provided function pointer in `%r9`, moves the function argument into `%r2`, and branches through the thunk so execution continues in the supplied callback after status has been captured.

## Dependencies
- s390 lowcore layout and asm offsets.
- `asm/nospec-insn.h` for the branch thunk macro.
- `asm/sigp.h` and other low-level machine headers used by the surrounding restart path.

## Integration points
- Callable from higher-level restart/re-IPL code that needs a full architectural save before invoking machine-control operations.
- Produces state in canonical lowcore save slots that firmware or subsequent restart code can inspect.

## Risks
- This code is entirely convention-sensitive: wrong offsets or incomplete save coverage would make post-failure analysis or restart state restoration unreliable.
- Because it runs in a restart context, ordinary debugging and recovery options are limited if it misbehaves.

## Test/build signals
- Build signals: `SYM_CODE_START(store_status)` / `SYM_CODE_END(store_status)` assembly integration and the local `clkcmp` symbol.
- Validation is mostly integration-level: successful restart/re-IPL flows and correct lowcore save-area contents in crash/restart diagnostics.

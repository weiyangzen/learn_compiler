# Research: sources/linux/tools/testing/selftests/arm64/fp/za-fork-asm.S

## Purpose
Assembly helper for checking SME ZA behavior across `fork()`. It seeds live ZA state with a magic pattern and verifies whether the post-fork context matches expected reset/inheritance semantics.

## Important APIs/Data Structures
Exports `fork_test` and `verify_fork`. Uses `MAGIC`, maximum vector-length storage, a `scratch`/shadow pattern area, and SME macros from `sme-inst.h` to start ZA and load/store ZA rows.

## Control Flow
`fork_test` enables ZA and writes a known pattern into the ZA array before returning to C. `verify_fork` reads current ZA state and returns a status based on whether it observes the expected child state.

## Dependencies
Depends on SME instruction support and `sme-inst.h`. It is linked with `za-fork.c`, which supplies process control and kselftest reporting.

## Integration Points
`za-fork.c` calls `fork_test()` before `fork()` and `verify_fork()` in the child path.

## Risks
The exact expected semantics are architecture/kernel specific and hidden behind assembly return codes, so C-side diagnostics are limited. Unsupported SME execution will trap if not guarded by the caller.

## Test/Build Signals
Assembler/link success plus the single `za-fork.c` kselftest result validate this helper.

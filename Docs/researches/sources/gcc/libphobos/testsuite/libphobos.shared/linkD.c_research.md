# Research: sources/gcc/libphobos/testsuite/libphobos.shared/linkD.c

## Purpose
This is a minimal C harness for a statically linked D-library test path. It calls exported initialization, test, and termination functions and translates their boolean outcomes into process exit status.

## Important APIs/data structures
- Declares three external functions expected from the linked D side: `runTests`, `lib_init`, and `lib_term`.
- Uses `EXIT_SUCCESS` and `EXIT_FAILURE` from `<stdlib.h>` and assertions are not involved; failures are expressed through return values.

## Control flow
- Call `lib_init()`. If it returns false, exit successfully immediately.
- Call `runTests()` and convert its boolean result into success or failure.
- Call `lib_term()`. If teardown fails, return failure regardless of the test result.
- Otherwise return the previously computed test status.

## Dependencies
- Depends entirely on a linked D library that provides the three declared symbols with C-callable linkage.
- Uses only the C standard library for exit-code constants.

## Integration points
- Serves as a simple host executable inside the `libphobos.shared` tests, validating the contract for D library lifecycle entry points.
- Bridges the C toolchain and D runtime/library implementation without any dynamic loading layer.

## Risks
- The `lib_init()` false path returns success, which is unusual; that only makes sense if the surrounding test interprets "not applicable / unsupported" as a pass-like skip condition.
- No diagnostics are emitted, so any failure is visible only through process status.
- Function signatures are assumed correct; ABI mismatches would show up as runtime corruption rather than compilation errors if declarations drift.

## Test/build signals
- `EXIT_SUCCESS` with `runTests()` true and `lib_term()` true is the expected pass case.
- `EXIT_FAILURE` signals either failing tests or teardown failure.
- A successful early return when `lib_init()` is false is itself a signal that the test harness supports a non-running configuration.

# Research: sources/llvm-project/flang/include/flang/Support/Flags.h

## Purpose
Declares process-wide LLVM command-line flags controlling delayed privatization features in Flang.

## Important APIs/Data Structures
Exports two external `llvm::cl::opt<bool>` variables: `enableDelayedPrivatization` and `enableDelayedPrivatizationStaging`.

## Control Flow
There is no control flow. The header lets translation units read the command-line options defined elsewhere.

## Dependencies
Depends on `llvm/Support/CommandLine.h` for `llvm::cl::opt`.

## Integration Points
Used by OpenMP lowering or related code paths that need to branch on delayed privatization support or staging behavior.

## Risks
External global options require exactly one definition. Since these flags are process-wide, tests or tools sharing a process must account for option state.

## Test/Build Signals
Build failures indicate missing or duplicate definitions. Behavioral tests should exercise compiler invocations with delayed privatization options enabled/disabled.

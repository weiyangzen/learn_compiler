# Research: sources/llvm-project/compiler-rt/lib/builtins/x86_64/floatundisf.S

## Purpose
Implements x86_64 unsigned 64-bit integer to floating-point conversion in assembly.

## Important APIs/Data Structures
- macros: `REL_ADDR`.

## Control Flow
Control enters through exported assembly labels, mutates architecture registers and stack slots according to the target ABI, optionally loops for probing or grouped save/restore work, then returns with the target return instruction.

## Dependencies
- includes `../assembly.h`.
- conditional compilation: `__x86_64__`.
- depends on target assembler syntax, psABI register names, and any included compiler-rt assembly macros.

## Integration Points
Integrated through compiler-rt builtins as an implementation of compiler-emitted helper symbols; callers are generated code, libgcc ABI compatibility layers, platform runtimes, or target startup code.

## Risks
- ABI drift is high risk: register saves, stack alignment, symbol names, and unwind expectations must match the target psABI exactly.

## Test/Build Signals
- source file size observed: 39 lines.
- build signal comes from target assembler acceptance plus link or ABI tests that reference the exported labels.

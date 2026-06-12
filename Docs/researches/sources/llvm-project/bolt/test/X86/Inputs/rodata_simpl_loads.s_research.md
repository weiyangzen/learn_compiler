# Research: sources/llvm-project/bolt/test/X86/Inputs/rodata_simpl_loads.s

## Purpose
This assembly fixture tests simplification of loads from read-only data. It provides byte, word, dword, and qword loads and comparisons against constants stored in `.rodata`.

## Important APIs/Data Structures
The only function is `main`. Data symbols in `.rodata` are `"I1"`, `"I2"`, `"s1"`, and `"s2"`, storing integers and identical strings. Instructions include `movzbl`, `cmpb`, `movl`, and `addl` using RIP-relative references to these read-only symbols.

## Control Flow
`main` is straight-line code. It loads bytes from `s1`, compares them with bytes from `s2`, loads `I1` and `I2`, adds integer values, and performs another load from `I2`.

## Dependencies
The file depends on x86-64 RIP-relative addressing and assembler support for quoted labels in `.rodata`. It has no calls or external runtime dependencies.

## Integration Points
BOLT uses this fixture for data-flow simplification that can reason about immutable `.rodata` values. It integrates code rewriting with binary data discovery and constant-load analysis.

## Risks
Read-only data must not be simplified if relocations or aliasing make values unknown. String labels without explicit alignment or size can make boundary inference fragile.

## Test/Build Signals
Signals include successful assembly, BOLT identifying the `.rodata` symbols, and simplification diagnostics or rewritten code that reflect constant values without changing semantics.

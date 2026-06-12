# Research: sources/llvm-project/bolt/include/bolt/Passes/FixRISCVCallsPass.h

## Purpose
Declares a RISC-V-specific pass that rewrites call forms into `PseudoCALL` pseudo instructions. This keeps relaxed calls expandable to address-range-safe `auipc`/`jalr` pairs while still allowing backend/JITLink relaxation back to shorter encodings when valid.

## Important APIs/Data Structures
`FixRISCVCallsPass` derives from `BinaryFunctionPass`, exposes `getName()` as `fix-riscv-calls`, declares `runOnFunctions(BinaryContext &)`, and has a private `runOnFunction(BinaryFunction &)`. No additional state is declared in the header.

## Control Flow
The pass entry point walks eligible functions and delegates per-function call rewriting to `runOnFunction`. The intended transformation happens before final address assignment so BOLT can move functions without preserving original short-call ranges.

## Dependencies
Depends on `BinaryPasses.h`, `BinaryContext`, `BinaryFunction`, and target-specific `MCPlusBuilder` support for recognizing and emitting RISC-V call pseudos.

## Integration Points
Integrates with the RISC-V relaxation and emission pipeline. It protects later function reordering, splitting, and address reassignment from limited-range relaxed call encodings and produces relocation-friendly pseudos for JITLink.

## Risks
Incorrect call classification could rewrite non-call instructions or miss relaxed calls that later overflow. The pass is target-specific; running it without RISC-V backend semantics would be meaningless or unsafe.

## Test/Build Signals
Build signal is successful linkage of the pass with RISC-V MC lowering. Runtime signals are emitted calls using `PseudoCALL`, no out-of-range relaxed calls after layout, and JITLink relaxation relocations appearing where expected.

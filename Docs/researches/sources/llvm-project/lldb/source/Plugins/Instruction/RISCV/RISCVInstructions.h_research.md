# Research: sources/llvm-project/lldb/source/Plugins/Instruction/RISCV/RISCVInstructions.h

## Purpose
This header defines the typed RISC-V instruction model used by LLDB's RISC-V emulator. It gives decoder output and executor input a strongly typed representation rather than relying on raw opcodes.

## Important APIs/data structures
`Rd` and `Rs` wrap destination/source register encodings and provide register read/write helpers implemented in the `.cpp`. Macros define common instruction layouts: I, S, U/J, R, shift, RS1-only, R4, and invalid-like forms. `RISCVInst` is a large `std::variant` covering base integer, RV64, M, A, F, D, invalid/reserved, hint, and nop forms. `InstrPattern` defines decode table entries, and `DecodeResult` stores the decoded variant, raw instruction, compressed flag, and matched pattern.

## Control flow
Decode code builds concrete structs such as `ADDI`, `B`, `LD`, or `FADD_D`; execution code visits the `RISCVInst` variant and invokes the matching overload. Helper functions extract common fields and support NaN boxing/unboxing.

## Dependencies
The header depends on `<cstdint>`, `<optional>`, `<variant>`, and LLVM `APFloat`. It forward declares `EmulateInstructionRISCV` to let `Rd`/`Rs` methods use the emulator without pulling in the full class definition.

## Integration points
`EmulateInstructionRISCV.cpp` consumes every type here for pattern decoding and execution. `RISCVCInstructions.h` lowers compressed instructions into the same variant alternatives, keeping executor integration unified.

## Risks
The `DERIVE_EQ` macro uses `std::memcmp` over struct storage, which is fragile if padding bytes are uninitialized. Adding a new instruction requires changes to struct definitions, the `RISCVInst` variant, decode patterns, and executor overloads. Variant size and compile time can grow as instruction coverage expands.

## Test/build signals
Compile-time signals catch missing types or mismatched constructors. Functional tests should verify decode-result equality, field extraction, variant visitation, and new-instruction additions across decode and execution layers.

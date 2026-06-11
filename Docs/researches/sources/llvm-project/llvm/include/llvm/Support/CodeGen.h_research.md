# Research: sources/llvm-project/llvm/include/llvm/Support/CodeGen.h

Source group: `group-006232-e67690ded611`
Grouped report: `Docs/researches/groups/group-006232-e67690ded611_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/CodeGen.h`
- Purpose: central enum/option vocabulary for code generation settings that must be shared across LLVM subsystems.
- Important symbols: relocation/code/PIC/PIE/TLS models, `ExceptionHandling`, `FloatABI::ABIType`, `EABI`, `CodeGenOptLevel`, `CodeGenFileType`, `FramePointerKind`, `ZeroCallUsedRegsKind`, `UWTableKind`, CFG modes, Win64 unwind mode.
- Configuration: `CodeModel::Model` is explicitly documented as synchronized with `CodeGenCWrappers.h`; `CodeGenOpt::getLevel` and `parseLevel` convert integers/chars to `CodeGenOptLevel`.
- Dependencies: minimal, only `<cstdint>` and `<optional>`, making this suitable as a low-level shared header.
- Integration role: ABI-like common language for targets, drivers, pass builders, and C wrappers.
- Risks/study notes: many enum numeric values are semantically stable once exposed to wrappers or CLI parsing; `parseLevel` only rejects chars below `'0'`, relying on `getLevel` to reject values above `3`.

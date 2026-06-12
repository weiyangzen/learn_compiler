# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterContext_mips.h

## Purpose
This header defines MIPS and MIPS64 DWARF/EHFrame register numbers and Linux user-area register layouts. It is the foundation for MIPS `RegisterInfo` tables and native process register buffers.

## Important APIs/data structures
The file declares two large enums: one for 32-bit MIPS register numbers and one for MIPS64. They cover GPRs, status/control registers, FPRs, MSA vector registers, and implementation/control fields. Data structures include `GPR_linux_mips`, `FPR_linux_mips`, `MSAReg`, `MSA_linux_mips`, and aggregate `UserArea`.

## Control flow
The file is declarative. Consumers use the enum constants and `offsetof` against the structs to build `RegisterInfo` entries and register-set buffers.

## Dependencies
It uses standard C integer and size headers. It does not include LLDB headers directly, which keeps the low-level register layout definitions reusable by metadata headers.

## Integration points
`RegisterInfos_mips.h` uses these types to compute GPR, FPR, and MSA offsets in `UserArea`. Native MIPS process code can use `UserArea` as a combined layout for ptrace/core-file register material.

## Risks
The enum order must stay aligned with ABI expectations. The GPR table stores MIPS registers as 64-bit fields even for 32-bit naming paths, so table code that halves sizes or adjusts offsets must be deliberate. Any mismatch in MSA control fields can break vector register display.

## Test/build signals
Compilation of `RegisterInfos_mips.h` is the main structural signal. Runtime tests should compare LLDB register offsets against Linux MIPS user-area definitions and validate DWARF numbers for unwind and expression evaluation.

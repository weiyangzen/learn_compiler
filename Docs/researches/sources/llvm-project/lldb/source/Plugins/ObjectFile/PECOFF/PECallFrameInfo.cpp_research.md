# Research: sources/llvm-project/lldb/source/Plugins/ObjectFile/PECOFF/PECallFrameInfo.cpp

## Purpose
`PECallFrameInfo.cpp` converts Windows x64 PE exception/unwind metadata into LLDB `UnwindPlan` objects. It reads the exception directory, finds a matching runtime-function record, decodes Win64 unwind opcodes, and produces rows describing CFA and saved-register locations.

## Important APIs and Data Structures
The file implements `PECallFrameInfo` and several local helpers. `UnwindCodesIterator` reads `UnwindInfo`, `UnwindCode`, and chained `RuntimeFunction` records. `EHInstruction` and `EHProgram` are an intermediate representation for push, allocate, frame-pointer setup, and register-save operations. `EHProgramBuilder` converts Win64 unwind opcodes into that program. `EHProgramRange` converts suffixes of the program into `UnwindPlan::Row` values.

## Control flow
`PECallFrameInfo` stores a `DataExtractor` for the exception directory at construction. `GetAddressRange` binary-searches runtime-function entries and returns the covered range. `GetUnwindPlan` requires a single continuous range, finds the runtime function, builds an EH program from `UnwindInfoOffset`, creates rows for distinct opcode offsets, appends them in reverse order, and marks the valid address range. Chained unwind records are followed by `UnwindCodesIterator`.

## Dependencies
The implementation depends on `ObjectFilePECOFF` for RVA/address conversion and image reads, LLDB `UnwindPlan`, x86_64 LLDB register enums, and LLVM `Win64EH` structs/opcode constants.

## Integration points
`ObjectFilePECOFF::CreateCallFrameInfo` constructs this object for AMD64 images with a populated exception table. The resulting `CallFrameInfo` feeds LLDB unwinding for Windows x64 PE modules.

## Risks
Only continuous ranges are supported. Unsupported or malformed unwind opcodes cause plan creation to fail. Register mapping is x86_64-specific. Binary search assumes exception directory runtime-function entries are sorted by address. Extended features beyond the handled Win64 unwind opcodes may be skipped or rejected.

## Test/Build Signals
Tests should cover simple prologues, large and small stack allocation, frame-pointer setup, saved nonvolatile GPRs and XMM registers, chained unwind info, machine-frame pushes, address-range lookup, and malformed unwind data. Build signals include compatibility with LLVM `Win64EH` layout and LLDB x86 register enum names.

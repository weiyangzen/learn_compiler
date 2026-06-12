# Research: sources/llvm-project/lldb/source/API/SBFunction.cpp

## Purpose
`SBFunction.cpp` exposes `lldb_private::Function` through the public `SBFunction` API. It provides names, addresses, ranges, argument metadata, type/block/language information, optimization status, and disassembly.

## Important APIs/data structures
`SBFunction` holds a raw non-owning `Function *` in `m_opaque_ptr`. Important APIs include `GetName`, `GetDisplayName`, `GetMangledName`, `GetBaseName`, `GetDescription`, `GetInstructions`, `GetStartAddress`, `GetEndAddress`, `GetRanges`, `GetArgumentName`, `GetPrologueByteSize`, `GetType`, `GetBlock`, `GetLanguage`, and `GetIsOptimized`.

## Control flow
Most accessors return null, empty wrappers, or zero when `m_opaque_ptr` is absent. `GetInstructions` validates target and module, locks the target API mutex, then calls `Disassembler::DisassembleRange` over the function address ranges. `GetEndAddress` computes the end of the first range by sliding the base address by the range byte size. `GetArgumentName` extracts argument variables from the function block. Type and language operations delegate through the function's compile unit and type.

## Dependencies
Dependencies include `Function`, `Block`, `VariableList`, `Type`, `CompileUnit`, `Disassembler`, `Module`, `Target`, address range wrappers, and several SB wrappers.

## Integration points
`SBFunction` is produced by symbol-context and frame APIs and feeds disassembly, type inspection, and source-level debugger clients. Its disassembly path integrates with `SBInstructionList`.

## Risks
The raw pointer is non-owning, so lifetime is governed by the owning module/symbol context. `GetEndAddress` only reports the first address range end; callers needing discontinuous functions must use `GetRanges`. Disassembly requires a target and module and forces live memory.

## Test/build signals
Tests should cover valid/invalid functions, mangled/display names, functions with multiple ranges, argument lookup, optimized compile units, and disassembly with target locking. Build signals include changes to `Function`, `AddressRanges`, and disassembler signatures.

# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterContextDummy.h

## Purpose
Declares the PC-only dummy register context used when LLDB needs a concrete `RegisterContext` without real thread registers.

## Important APIs/data structures
The class derives from `lldb_private::RegisterContext`, defines a `SharedPtr` typedef, declares the standard register enumeration/read/write/checkpoint/translation overrides, and stores `m_reg_set0` plus `m_pc_reg_info`.

## Control flow
The public API is the full `RegisterContext` surface, but the implementation only supports enumerating and reading the PC. Copy and assignment are deleted to keep the manually managed register-set metadata single-owner.

## Dependencies
Depends on `RegisterContext`, `SymbolContext`, LLDB private declarations, and standard vector/shared pointer support through included headers.

## Integration points
Provides a small substitute context for stack and thread layers that cannot obtain real architecture-specific state.

## Risks
Because it advertises a real register set with only one register, consumers that assume complete architecture state can misbehave. Manual pointer ownership in the metadata requires destructor discipline.

## Test/build signals
Compile signals are override compatibility with `RegisterContext`. Runtime signals are successful construction, PC lookup, and expected failure for writes and all-register operations.

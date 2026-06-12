# Research: sources/llvm-project/lldb/source/Plugins/ABI/ARC/ABISysV_arc.h

## Purpose
Declares the ARC SysV ABI plugin class used by LLDB to describe register metadata, call setup, return values, unwinding, and address validation for ARC processes.

## Important APIs/data structures
`ABISysV_arc` derives from `lldb_private::RegInfoBasedABI`. It declares standard ABI overrides plus a specialized `PrepareTrivialCall` overload that takes an LLVM function prototype and `ABI::CallArgument` array, and a specialized `GetReturnValueObjectImpl` for LLVM IR return types. It stores mutable optional state `m_is_reg_file_reduced` to remember whether the target has a reduced ARC register file.

## Control flow
Instances are meant to be created through `CreateInstance`; the inherited constructor is private. Inline validators require 4-byte-aligned CFAs and 2-byte-aligned code addresses. The implementation uses `IsRegisterFileReduced` to decide whether four or eight registers are available for arguments.

## Dependencies
The header depends on `<optional>`, `lldb/Target/ABI.h`, and LLDB private declarations. It references `Thread`, `ValueList`, `StackFrameSP`, `ValueObjectSP`, `UnwindPlanSP`, `RegisterInfo`, `ProcessSP`, `ArchSpec`, `llvm::Type`, and `ABI::CallArgument`.

## Integration points
The static plugin name is `sysv-arc`. The class is part of the ARC ABI plugin library and connects LLDB expression calls to ARC register/stack argument placement. `GetRegisterInfoArray` exposes the ABI's DWARF/generic register mapping to `RegInfoBasedABI`.

## Risks
Several methods are declared even though the implementation returns false or null for argument extraction, default unwind, and legacy trivial calls. The reduced-register-file cache means ABI behavior may depend on the first successful `rf_build` read.

## Test/build signals
Compilation validates the class against `RegInfoBasedABI` and `ABI` virtual APIs. Runtime tests should confirm ABI selection for ARC, reduced vs full register-file call setup, and 2-byte code-address validation.

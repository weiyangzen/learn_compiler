# Research: sources/llvm-project/lldb/source/Plugins/ABI/X86/ABISysV_x86_64.cpp

## Purpose
Implements LLDB's System V x86_64 ABI plugin. It supplies process/architecture matching, trivial expression-call setup, argument extraction, return-value materialization, unwind-plan defaults, register volatility rules, and generic register-number mapping for Darwin-like, ELF Unix-like, and unknown x86_64 targets that use the SysV calling convention.

## Important APIs and Data Structures
The main class is `ABISysV_x86_64`, registered through `LLDB_PLUGIN_DEFINE` and `PluginManager::RegisterPlugin`. ABI behavior centers on `PrepareTrivialCall`, `GetArgumentValues`, `SetReturnValueObject`, `GetReturnValueObjectSimple`, `GetReturnValueObjectImpl`, `CreateFunctionEntryUnwindPlan`, `CreateDefaultUnwindPlan`, `RegisterIsCalleeSaved`, and `GetGenericNum`. The local `dwarf_regnums` enum provides DWARF register numbers for unwind rows. Return-value logic uses `CompilerType`, `ValueObjectConstResult`, `ValueObjectMemory`, `RegisterValue`, `DataExtractor`, and `DataBufferHeap`; aggregate reconstruction uses vectors of field offsets and field `CompilerType`s.

## Control flow
`CreateInstance` accepts only `x86_64` triples with supported SysV-like operating systems or simulator/MacABI mobile environments. `PrepareTrivialCall` writes up to six integer/pointer arguments into generic argument registers, aligns the stack to 16 bytes, pushes the return address, then writes SP and PC. `GetArgumentValues` reads integer and pointer arguments first from six argument registers and then from the stack after the return address. Return-value reading first tries scalar, pointer, floating, and vector fast paths; aggregate handling then flattens fields and reconstructs <=128-bit register returns from `rax`, `rdx`, `xmm0`, and `xmm1`, falling back to memory via the address in `rax`.

## Dependencies
Depends on LLVM `StringSwitch`, `STLExtras`, and `Triple`; LLDB plugin, process, target, register, stack-frame, unwind-plan, value-object, data-extractor, log, and status APIs. The file is built by the ABI/X86 CMake target with `Support`, `TargetParser`, `lldbCore`, `lldbSymbol`, `lldbTarget`, and `lldbValueObject`.

## Integration points
The plugin is initialized by `ABIX86::Initialize` and selected by LLDB's ABI plugin manager when a process triple matches SysV x86_64. Expression evaluation depends on `PrepareTrivialCall`; frame unwinding uses the default unwind plans; value display after calls uses return-value extraction; register augmentation and MC register data are inherited from `ABIX86_64`/`ABIX86`.

## Risks
Only six trivial-call arguments are supported, so expression calls needing stack-passed arguments fail. Aggregate return reconstruction is heuristic and comments acknowledge memory-return ambiguity because `rax` may no longer reliably hold the storage address. Complex floats and 80-bit long doubles are not handled. The implementation is sensitive to exact register names and to target register contexts exposing expected generic numbers.

## Test/Build Signals
Build coverage comes from compiling `lldbPluginABIX86`. Runtime signals include successful expression calls on SysV x86_64 targets, correct argument reads in ABI tests, correct scalar/vector/small-aggregate return values, and stable unwinding from function entries and frame-pointer fallback rows.

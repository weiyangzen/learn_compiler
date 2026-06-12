# Research: sources/llvm-project/lldb/source/Plugins/ABI/PowerPC/ABISysV_ppc64.cpp

## Purpose
Implements LLDB's 64-bit PowerPC System V ABI plugin. It supports endian-specific register tables, inferior call setup with TOC/LR stack state, argument retrieval, return-value extraction through a dedicated helper, unwind plans, and preserved-register classification.

## Important APIs/data structures
- `GetRegisterInfoArray` chooses `g_register_infos_ppc64le` or `g_register_infos_ppc64` based on process byte order.
- `CreateInstance` accepts `arch.GetTriple().isPPC64()`.
- `PrepareTrivialCall` handles register arguments, stack frame allocation, LR, r12, TOC r2 save, and SP update.
- Anonymous `ReturnValueExtractor` reconstructs scalar, pointer, vector, struct/class, homogeneous aggregate, and memory returns.
- `GetByteOrder` reads byte order from the process.

## Control flow
Initialization registers `sysv-ppc64`. `PrepareTrivialCall` rejects more than eight arguments, writes arguments to generic registers, 16-byte-aligns `sp`, allocates 544 bytes, stores return address at `sp + 16`, writes LR and r12, saves TOC r2 at endian-dependent offset 24 or 40, saves the old SP at the new frame base, then updates SP and PC.

`GetArgumentValues` uses endian-dependent stack offsets, reads six register arguments before stack arguments, and supports integer/enumeration/pointer values. Return setting writes integer/pointer values up to 64 bits to `r3`; floating-point setting copies bytes but does not visibly write an FP register. Return extraction delegates to `ReturnValueExtractor`, which reads GPRs, FPRs, or vector registers, treats large structs as memory through `r3`, handles homogeneous float aggregates through FPRs, and reconstructs smaller structs from GPR byte streams with packed-struct awareness.

Unwind plans use LR as previous PC at entry and a default frame-chain plan with saved LR and condition register at CFA offsets.

## Dependencies
Uses LLDB plugin/process/register/value/unwind APIs, LLVM support/triple helpers, PPC64 DWARF register headers, PPC64 process register info headers, and Clang type-system support for packed record detection.

## Integration points
Built into `lldbPluginABIPowerPC`, registered through `PluginManager`, and initialized by `ABIPowerPC.cpp`. It depends on `lldbPluginTypeSystemClang` in the local CMake target because return extraction inspects Clang record attributes.

## Risks
Return-value extraction is complex and byte-order sensitive. Floating-point return setting appears incomplete. `ReadIntegerArgument` uses six register arguments despite preparing up to eight, so argument retrieval behavior should be tested carefully. Packed-struct handling depends on Clang record availability; non-Clang type systems may get reduced fidelity.

## Test/build signals
Build signal is successful link with process utility register tables and TypeSystemClang. Runtime signals should cover big- and little-endian register table selection, TOC save offsets, simple and GDB-style expression calls, scalar/float/vector/homogeneous aggregate/packed struct returns, large struct memory returns, and PPC64 unwind plans.

# Research: sources/llvm-project/lldb/source/Plugins/ABI/X86/ABIX86.cpp

## Purpose
Implements shared X86 ABI plugin initialization and dynamic register augmentation. It registers all concrete X86 ABI variants and synthesizes supplementary subregisters when a target register context exposes only larger base registers.

## Important APIs and Data Structures
`ABIX86::Initialize` and `Terminate` forward to the MacOSX i386, SysV i386, SysV x86_64, and Windows x86_64 plugins. `ABIX86::AugmentRegisterInfo` extends `MCBasedABI` behavior. Internal data structures include `RegKind`, `RegData`, `BaseRegToRegsMap`, helper macros for GPR/STMM/YMM register families, and helper functions `addPartialRegisters`, `addCombinedRegisters`, and `makeBaseRegMap`.

## Control flow
After base MC augmentation, the method obtains the process architecture address size to choose 32-bit or 64-bit maps. It first detects whether any known subregister already exists and aborts to avoid duplicates. It records base-register indices for present full registers, groups requested subregisters by kind, then adds 32-bit, 16-bit, high-byte, low-byte, MM, and combined YMM registers with value-register links back to the base registers.

## Dependencies
Uses concrete X86 ABI headers, `PluginManager`, `Process`, `DynamicRegisterInfo`, LLVM dense maps/sets/vectors through included headers, and `MCBasedABI` inherited helpers such as `addSupplementaryRegister`.

## Integration points
Concrete ABI classes inherit this augmentation through `ABIX86`/`ABIX86_i386`/`ABIX86_64`. Remote process register contexts that omit aliases such as `eax`, `ax`, `al`, `xmmN`, or `ymmN` can still expose those registers to LLDB users through synthesized supplementary registers.

## Risks
The augmentation is name-driven and depends on conventional register names. It aborts all augmentation if any subregister name is already present, which avoids duplicates but can miss other missing aliases in mixed register sets. Combined YMM construction requires matching lower and high-half register data and correct byte sizes.

## Test/Build Signals
Build success for `lldbPluginABIX86` verifies the shared ABI code. Runtime signals include complete `register read` alias coverage for x86/i386/x86_64 targets, correct value-register relationships, and no duplicate supplementary registers when remote stubs already provide aliases.

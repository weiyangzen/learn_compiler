# Research: sources/llvm-project/lldb/source/Plugins/ABI/X86/ABIX86.h

## Purpose
Declares the common base for LLDB X86 ABI plugins. It centralizes plugin-family initialization and shared register-info augmentation for concrete i386 and x86_64 ABI implementations.

## Important APIs and Data Structures
`ABIX86` derives from `lldb_private::MCBasedABI`. It exposes static `Initialize` and `Terminate` methods and overrides protected `AugmentRegisterInfo(std::vector<DynamicRegisterInfo::Register> &regs)`. The constructor is private via inherited `MCBasedABI` access so concrete classes control instantiation.

## Control flow
Concrete ABI plugins inherit this base, call its augmentation through virtual dispatch, and then rely on the implementation to add missing aliases after MC register information has been loaded. Static initialization fans out to concrete ABI classes in the `.cpp` implementation.

## Dependencies
Includes `lldb/Target/ABI.h` and `lldb/lldb-private.h`. The override depends on `DynamicRegisterInfo::Register` and on the `MCBasedABI` contract for MC-backed register metadata.

## Integration points
This header is included by `ABIX86_64.h`, `ABIX86_i386.h`, and the implementation file. It is the common layer used by SysV x86_64, Windows x86_64, SysV i386, and MacOSX i386 ABI plugins.

## Risks
Because this class owns shared register augmentation, mistakes affect all X86 ABI variants. The header itself is intentionally small; most risk is in the implementation's assumptions about register names and base-register sizes.

## Test/Build Signals
Compilation confirms compatibility with the `MCBasedABI` interface. Behavioral signals include plugin-family initialization and consistent supplementary register exposure across both 32-bit and 64-bit X86 targets.

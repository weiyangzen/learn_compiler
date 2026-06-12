# Research: sources/llvm-project/lldb/source/Plugins/Process/elf-core/RegisterContextPOSIXCore_arm64.h

## Purpose
Declares the ARM64 POSIX ELF core register context and its extended-register state.

## Important APIs and Data Structures
The class exposes a static `Create` factory, read/write register APIs, whole-register serialization stubs, single-step stub, protected constructor and GPR/FPR hooks, and private helpers for SVE buffer access, context configuration, and SVE offset calculation. State includes data extractors for GPR/FPR and optional ARM64 regsets, SVE state/vector length, packed SME pseudo registers, and an ARM64 register flags detector.

## Control flow
The factory determines which optional register sets are present, then constructs register metadata accordingly. Read paths use the stored data extractors and dynamic offsets configured by vector length and feature masks.

## Dependencies
It depends on ARM64 process utility register context/info classes, SVE ptrace definitions, register flag detection, ELF-core register utilities, and LLDB data buffer/extractor types.

## Integration points
Used by ELF-core thread code for ARM64 core files and by `ProcessElfCore` indirectly through AUXV and note parsing.

## Risks
The header encodes many optional feature members, so adding or renaming ARM64 regsets requires coordinated updates across register-info masks, `RegisterUtilities`, and the implementation. Packed pseudo-register layout is protected by a static assert but still part of the read-offset contract.

## Test/Build Signals
ARM64 core-file tests with varied optional regsets are the key behavioral signal. Compile coverage should validate all feature mask and detector APIs.

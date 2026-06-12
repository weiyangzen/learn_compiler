# Research: sources/llvm-project/lld/Common/TargetOptionsCommandFlags.cpp

## Purpose
This file bridges lld to LLVM codegen command-flag helpers. It exposes target option, relocation model, code model, CPU, and target feature queries through lld common wrapper functions.

## Important APIs/Data Structures
`initTargetOptionsFromCodeGenFlags` returns `llvm::TargetOptions` initialized from LLVM codegen flags with an empty `Triple`. `getRelocModelFromCMModel` returns the explicit relocation model, if any. `getCodeModelFromCMModel` returns the explicit code model, if any. `getCPUStr` and `getMAttrs` forward CPU and machine-attribute strings from LLVM codegen.

## Control Flow
Drivers call these wrappers after LLVM command-line parsing has registered and parsed codegen flags. Each wrapper is a direct forward to `llvm::codegen` APIs.

## Dependencies
The file depends on lld target option declarations, LLVM codegen command flags, target options, target triples, and `std::optional`.

## Integration Points
LTO and target-specific driver setup use these wrappers when configuring LLVM code generation. `CommonLinkerContext` ensures `RegisterCodeGenFlags` construction happens early enough for the underlying flags to exist.

## Risks
These wrappers inherit LLVM codegen global flag state, so repeated in-process invocations need proper context/flag handling. Passing an empty triple to target option initialization may rely on LLVM defaults.

## Test/Build Signals
Tests should cover command-line CPU/features, relocation model, code model, and LTO target option propagation. Build signals mainly track LLVM codegen command flag API changes.

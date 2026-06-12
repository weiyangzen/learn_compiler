# Research: sources/llvm-project/flang/lib/Optimizer/CodeGen/Target.cpp

## Purpose
This file implements target-specific ABI marshalling rules for Flang codegen. It maps FIR-level complex, character, integer, and derived-type signatures to the forms expected by LLVM IR for each supported target triple.

## Important APIs/Data Structures
The central abstraction is `CodeGenSpecifics`, with concrete `GenericTarget` and target subclasses such as `TargetI386`, `TargetX86_64`, `TargetAArch64`, `TargetPPC64le`, `TargetRISCV64`, `TargetAMDGPU`, `TargetNVPTX`, and `TargetLoongArch64`. The file uses `CodeGenSpecifics::Marshalling` entries made of MLIR types plus ABI `Attributes` such as alignment, `byval`, `sret`, append, and integer extension.

## Control Flow
Generic logic covers complex memory type, boxchar memory and argument layout, integer extension, and unsupported struct defaults. Target subclasses override complex argument/return and struct argument/return classification. X86-64 implements System V aggregate classification; AArch64 handles HFA and register availability; PPC64le and LoongArch64 flatten records according to their ABIs. Factory overloads of `CodeGenSpecifics::get` select the implementation based on `llvm::Triple`.

## Dependencies
The file depends on FIR type utilities, kind mapping, data layout helpers, fatal TODO support, MLIR builtin types, and LLVM triple/float semantics utilities.

## Integration Points
`TargetRewrite.cpp` queries this file to rewrite function signatures and calls. `TypeConverter.cpp` queries it for boxchar memory representation. Correctness is visible in generated LLVM signatures and ABI attributes.

## Risks
Many ABI corners are target-specific and easy to regress: register exhaustion, aggregate padding, HFA detection, extension attributes, and complex return conventions. Unsupported types use TODOs, notably several complex precisions, default struct passing, and NVPTX complex handling.

## Test/Build Signals
Tests should compile BIND(C), VALUE derived-type, complex argument/return, character, and small integer interop cases across supported triples. Build failures would appear when target subclasses drift from `CodeGenSpecifics` virtual APIs or MLIR type utilities.

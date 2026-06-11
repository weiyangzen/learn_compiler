# Research: sources/llvm-project/clang/lib/CodeGen/Targets/AArch64.cpp

Source group: `group-004895-086a0e8b443e`
Grouped report: `Docs/researches/groups/group-004895-086a0e8b443e_research.md`

## `sources/llvm-project/clang/lib/CodeGen/Targets/AArch64.cpp`
Purpose: implements AArch64 ABI classification, variadic argument handling, SME/branch-protection/ptrauth target hooks, and Windows-AArch64-specific linker/stack-probe behavior.

Important symbols/configuration:
- `AArch64ABIInfo : ABIInfo`:
  - Tracks `AArch64ABIKind Kind`.
  - Special-case `WinX86_64CodegenInfo` for Arm64EC varargs classification through x86_64 rules.
  - Core classification methods: `classifyReturnType`, `classifyArgumentType`, `coerceIllegalVector`, `coerceAndExpandPureScalableAggregate`, `passAsAggregateType`, `passAsPureScalableType`, `flattenType`.
  - SVE support: `convertFixedToScalableVectorType`, recognition of `SveFixedLengthData` / `SveFixedLengthPredicate`, PST expansion.
  - Variadic lowering: `EmitDarwinVAArg`, `EmitAAPCSVAArg`, `EmitMSVAArg`, dispatcher `EmitVAArg`.
  - ABI naming: `appendAttributeMangling` for target clones/FMVs.
- `AArch64SwiftABIInfo`: Swift ABI legality for vector types.
- `AArch64TargetCodeGenInfo`:
  - overrides ARC marker, DWARF EH SP reg, return-slot interference, target attrs, asm scalarization, ABI diagnostics, inlining checks.
  - `setTargetAttributes` applies branch-protection attrs and pointer-auth attrs.
- `WindowsAArch64TargetCodeGenInfo`:
  - Windows linker flags: `/DEFAULTLIB:` and `/FAILIFMISMATCH:`.
  - Adds stack-probe attrs for definitions.

Dependencies:
- `ABIInfoImpl.h`, `TargetInfo.h`, AST decls, diagnostics, `llvm/TargetParser/AArch64TargetParser.h`.
- Relies heavily on `ASTContext`, `TargetInfo`, `CGCXXABI`, LLVM type construction, and Clang target feature parsing.

Integration role:
- This file is the AArch64-specific ABI policy implementation behind the `TargetCodeGenInfo`/`ABIInfo` hooks.
- It decides register vs indirect passing, HFA/HVA handling, scalable vector coercion, varargs layout, and function attribute enforcement.
- It also performs frontend diagnostics for ABI-invalid calls, especially around soft-float and Arm SME streaming/new ZA/ZT0 constraints.

Risks:
- SVE/PST logic is intricate: fixed-length SVE types are represented as scalable IR types for ABI purposes, and the register counters `NSRN`/`NPRN` are easy to misuse.
- Darwin/AAPCS/Win64/Arm64EC all diverge in important ways; cross-ABI regressions are plausible.
- `EmitAAPCSVAArg` manually mirrors va_list layout and register/stack transitions, so structure/layout mismatches would be severe.
- Inlining diagnostics depend on SME attribute interpretation; mistakes can produce invalid always-inline behavior.

Study notes:
- The highest-signal paths are `classifyArgumentType`, `classifyReturnType`, and `EmitAAPCSVAArg`.
- Follow the register accounting variables: `NSRN` for FP/SIMD/SVE data vectors, `NPRN` for predicate registers.
- The target-codegen class here is not just attribute plumbing; it also enforces ABI correctness with diagnostics.

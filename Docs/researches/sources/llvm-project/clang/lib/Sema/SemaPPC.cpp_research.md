# Research: sources/llvm-project/clang/lib/Sema/SemaPPC.cpp

Source group: `group-004978-495ffb3b2b60`
Grouped report: `Docs/researches/groups/group-004978-495ffb3b2b60_research.md`

## `sources/llvm-project/clang/lib/Sema/SemaPPC.cpp`
- Purpose: PowerPC-specific semantic checks in Clang Sema, mainly for builtins, MMA/VSX type validation, AIX compatibility warnings, and `target_clones` attribute normalization/validation.
- Important symbols/configuration: `SemaPPC::CheckPPCBuiltinFunctionCall` is the main dispatcher; `isPPC_64Builtin` gates 64-bit-only builtins; `checkAIXMemberAlignment` warns on 16-byte-aligned record fields passed through parms on AIX; `BuiltinPPCMMACall` and `DecodePPCMMATypeFromStr` implement custom MMA builtin signature decoding from descriptor strings; `BuiltinVSX` enforces 3-arg vector/vector/constant patterns; `CheckPPCMMAType` rejects direct use of restricted MMA value types except via pointers/arrays.
- Dependencies: Heavy use of `ASTContext`, `TargetInfo`, `BuiltinInfo`, `CallExpr`, Clang diagnostics, and generated tables from `BuiltinsPPC.def` and `PPCTypes.def`; feature validation relies on `Builtin::evaluateRequiredTargetFeatures` and `Context.getFunctionFeatureMap`.
- Integration role: Sits between parsed builtin calls/attributes and later IR generation, ensuring PPC-specific ABI, ISA feature, constant-range, and exact-type requirements are enforced before codegen. It also rewrites builtin call result types for custom MMA handling.
- Risks: Large switch over builtin IDs is brittle and easy to drift from target definitions; some checks assume constant evaluation succeeded after prior validation; descriptor-string decoding for MMA types is compact but hard to audit; attribute parsing only supports a narrow `cpu=`/`default` subset and rejects feature strings for `target_clones`.
- Study notes: Track the return convention carefully: these checkers generally return `true` on diagnosed error and `false` on success. For MMA builtins, first decode return type, then validate each argument type and optional integer mask constraint. The AIX alignment warning path is very specific: implicit cast of parm var of record type, then field scan for `AlignedAttr == 16 bytes`.

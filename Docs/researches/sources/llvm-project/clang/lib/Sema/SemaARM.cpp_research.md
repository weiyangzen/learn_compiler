# Research: sources/llvm-project/clang/lib/Sema/SemaARM.cpp

Source group: `group-004964-6f0e39f4ac0e`
Grouped report: `Docs/researches/groups/group-004964-6f0e39f4ac0e_research.md`

## `sources/llvm-project/clang/lib/Sema/SemaARM.cpp`
Purpose: ARM/AArch64 target-specific semantic checks for builtins and attributes. This file is the dispatch and validation layer between parsed ARM intrinsics/attributes and Clang’s generic `Sema`, covering MTE, NEON/SVE/SME/MVE/CDE builtins, special registers, streaming-mode rules, coprocessor immediates, exclusive-load/store builtins, and several ARM-only attributes.

Important symbols/configuration:
- `SemaARM::BuiltinARMMemoryTaggingCall` enforces pointer/integer argument shapes for AArch64 MTE intrinsics and sometimes rewrites the call type from the pointer operand.
- `BuiltinARMSpecialReg` validates ACLE special-register string literals, including structured `cp...:...` / `S<op0>_<op1>_...` forms and AArch64 PSTATE immediate-write restrictions.
- `CheckImmediateArg`, `PerformNeonImmChecks`, `PerformSVEImmChecks` centralize immediate range/set validation using `ImmCheckType`.
- `getArmStreamingFnType`, `checkArmStreamingBuiltin`, `CheckSVEBuiltinFunctionCall`, `CheckSMEBuiltinFunctionCall`, `CheckNeonBuiltinFunctionCall` enforce SME/SVE streaming compatibility and immediate constraints.
- `CheckARMBuiltinExclusiveCall` performs the detailed semantics for `ldrex`/`strex`-style atomics: pointer qualification rewriting, allowed value categories/types, target size support, ARC ownership rejection, and return-type fixing.
- Attribute handlers include `handleBuiltinAliasAttr`, `handleNewAttr`, `handleCmseNSEntryAttr`, `handleInterruptAttr`, `handleInterruptSaveFPAttr`, plus SME definition validation in `CheckSMEFunctionDefAttributes`.
- Multiple tables are generated from `.inc` files such as `arm_sme_streaming_attrs.inc`, `arm_sve_sema_rangechecks.inc`, `arm_neon.inc`, and alias tables.

Dependencies:
- Heavy use of core `Sema` services: implicit conversions, constant-argument evaluators, assignment constraint checking, and diagnostics.
- Depends on `ASTContext`, `TargetInfo`, `FunctionProtoType` SME attribute bits, `BuiltinInfo`, and target builtin ID namespaces `ARM` / `AArch64`.
- Generated include tables are critical; much behavior is data-driven rather than handwritten.

Integration role:
- This is the semantic choke point for ARM-family frontend builtins before IR lowering/codegen.
- It normalizes call ASTs (`setArg`, `setType`) so downstream stages see target-correct types and qualifiers.
- It also links target features, language attributes, and function-type SME state into builtin legality.

Risks:
- Several paths are table-driven via `.inc`; correctness depends on consistency between generated metadata and these validators.
- `CheckNeonBuiltinFunctionCall` contains a comment marking one type-code check as “effectively dead code”, which is a maintenance smell.
- Streaming-mode logic is subtle: feature-expression parsing, locally streaming attrs, and SME/SVE dual-mode builtins can drift from backend expectations.
- Special-register validation intentionally only partially validates some named forms; hardware/backend may reject cases sema accepts.

Study notes:
- Read the file in layers: MTE/special regs first, then immediate-check helpers, then SVE/SME streaming enforcement, then exclusive atomics, then attribute handling.
- The `.inc` inclusions define much of the target surface area; understanding those generated tables is necessary to see full coverage.
- Watch how semantic checks often both validate and mutate AST node types, not just diagnose.

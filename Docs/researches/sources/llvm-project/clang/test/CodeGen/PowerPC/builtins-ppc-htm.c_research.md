# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-htm.c

Source group: `group-005170-a01089ad98dd`
Grouped report: `Docs/researches/groups/group-005170-a01089ad98dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-htm.c`
Purpose: Positive and negative coverage for Hardware Transactional Memory builtins on PowerPC.

Important symbols/configuration: `test1` exercises transaction begin/end, abort/checkpoint/reclaim/resume/suspend/test, TEXASR/TFHAR/TFIAR getters and setters, plus condition-code abort variants like `tabortdc`, `tabortdci`, `tabortwc`, `tabortwci`. With `+htm`, each call must lower to the corresponding `@llvm.ppc.*` intrinsic. Without `+htm`, each builtin must produce a “needs target feature htm” error.

Dependencies: Requires PowerPC target registration and `+altivec +htm` for the positive path. The negative run uses `-emit-llvm-only` and checks diagnostics.

Integration role: This is the feature-gating and intrinsic-mapping test for the HTM builtin surface. It ensures the frontend does not accept HTM builtins unless the architectural feature is explicitly enabled.

Risks: Like other diagnostic tests, it is sensitive to error wording. It verifies intrinsic selection but not operand legality beyond simple constants and loaded values.

Study notes: The file is effectively a catalog of HTM builtins. The paired positive/negative structure makes it useful for tracing which frontend names correspond to which `llvm.ppc.*` intrinsics and which are pure feature-gated.

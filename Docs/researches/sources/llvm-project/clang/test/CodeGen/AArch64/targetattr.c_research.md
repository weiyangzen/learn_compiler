# Research: sources/llvm-project/clang/test/CodeGen/AArch64/targetattr.c

Source group: `group-005162-bafc4708abf9`
Grouped report: `Docs/researches/groups/group-005162-bafc4708abf9_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/targetattr.c`
Purpose: comprehensive LLVM IR attribute test for AArch64 `target(...)` parsing and normalization. It covers `arch=`, `cpu=`, `tune=`, feature add/remove syntax, branch protection, Apple CPUs, and SME streaming annotations.

Important symbols/configuration: many empty functions each attach one target string; FileCheck validates the emitted LLVM function attributes, especially `"target-features"`, `"target-cpu"`, `"tune-cpu"`, `vscale_range`, and SME-specific `"aarch64_pstate_sm_enabled"` / `"aarch64_pstate_sm_body"`. Examples show equivalence classes like `+sve2` vs `cpu=neoverse-v1+sve2`, and `+nosve` vs `no-sve`.

Dependencies/integration: depends on Clang target-attribute parsing and LLVM IR attribute emission, not on any ACLE header. It is effectively a normalization oracle for frontend-to-IR target metadata.

Risks/study notes: the file is dense but valuable for understanding how user-facing target strings collapse into canonical feature sets. The final attribute block is the real source of truth; the empty function bodies are just anchors.

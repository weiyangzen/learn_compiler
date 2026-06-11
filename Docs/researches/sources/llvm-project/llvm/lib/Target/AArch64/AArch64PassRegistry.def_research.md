# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64PassRegistry.def

Source group: `group-006406-04af4f69a18f`
Grouped report: `Docs/researches/groups/group-006406-04af4f69a18f_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64PassRegistry.def`

Purpose: X-macro registry of AArch64 backend passes. This file is meant to be included multiple times with different macro definitions so pass names and constructors can be harvested without duplicating the pass list.

Important symbols/configuration:
- No include guard by design; comment explicitly says so.
- Defines empty fallback macros for `MODULE_PASS`, `FUNCTION_PASS`, and `MACHINE_FUNCTION_PASS`, then invokes them for each registered pass and undefines them after use.
- Visible registry entries include:
  - module pass: `"aarch64-lower-homogeneous-prolog-epilog"`
  - machine-function passes such as `"aarch64-a57-fp-load-balancing"`, `"aarch64-branch-targets"`, `"aarch64-ccmp"`, `"aarch64-copyelim"`, `"aarch64-expand-pseudo"`, `"aarch64-ptrauth"`, `"aarch64-sls-hardening"`, and others.
- There are no `FUNCTION_PASS` entries in this snippet; the macro is still defined/undefined to keep inclusion patterns uniform.

Dependencies:
- Depends on includers providing compatible macro definitions and having the referenced pass factory symbols visible.
- Registry strings are the pass-pipeline names; constructor expressions such as `AArch64A57FPLoadBalancingPass()` are the creation hooks.

Integration role: this file is central pass-registration metadata for the AArch64 backend. It binds textual pipeline names to pass-construction expressions and allows different registries or pass builders to consume one canonical list.

Risks:
- String names are effectively API surface for pass pipelines; renaming them can break downstream pass pipeline specifications.
- The X-macro pattern is concise but easy to misuse if an includer forgets to define macros consistently.
- Registry order can matter for generated tables or user-facing listings depending on the includer.

Study notes:
- Treat this as declarative metadata, not executable pass logic.
- The presence of `"aarch64-a57-fp-load-balancing"` is relevant context for the PBQP constraint file’s comments, but this file only registers passes; it does not show scheduling or invocation order.

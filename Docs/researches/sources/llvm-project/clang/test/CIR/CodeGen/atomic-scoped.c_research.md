# Research: sources/llvm-project/clang/test/CIR/CodeGen/atomic-scoped.c

Source group: `group-005052-e6f12259ac37`
Grouped report: `Docs/researches/groups/group-005052-e6f12259ac37_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/atomic-scoped.c`
- Purpose: extensive test of scoped atomic builtins and syncscope lowering, including dynamic memory-scope selection.
- Key symbols: wrappers around `__scoped_atomic_*` intrinsics for load/store/xchg/cmpxchg/fetch ops and `dynamic_sync_scope`.
- Configuration: inspects CIR before `cir-target-lowering`, after lowering, plus LLVM/classic output. On x86_64, non-system scopes collapse to `system`.
- Integration role: validates two stages: front-end CIR captures source scopes like `single_thread`, `device`, `workgroup`, etc.; target lowering canonicalizes unsupported scopes for the target.
- Risks/study notes: the file is intentionally repetitive because each builtin shape has slightly different result/ordering semantics. `dynamic_sync_scope` is the most informative case for study because it shows switch-based expansion over runtime scope values.

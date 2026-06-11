# Research: sources/llvm-project/clang/test/CodeGenCXX/init-priority-attr.cpp

Source group: `group-005787-17c2a56c9baa`
Grouped report: `Docs/researches/groups/group-005787-17c2a56c9baa_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/init-priority-attr.cpp`
- Purpose: checks ordering and grouping of global constructors with `init_priority` attributes.
- Important symbols/config: globals `b` at priority 200, `a1/a` at 300, default-priority `c`/`C::a`; ctor bodies call `foo(n)` so ordering is observable in IR.
- Dependencies/integration: Darwin x86_64 at `-O2`; inspects `@llvm.global_ctors` and separate `_GLOBAL__I_000200`, `_GLOBAL__I_000300`, default init helper.
- Risks/study notes: startup-order ABI test; breakage changes observable initialization order.

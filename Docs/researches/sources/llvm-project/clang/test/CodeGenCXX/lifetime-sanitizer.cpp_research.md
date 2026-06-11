# Research: sources/llvm-project/clang/test/CodeGenCXX/lifetime-sanitizer.cpp

Source group: `group-005787-17c2a56c9baa`
Grouped report: `Docs/researches/groups/group-005787-17c2a56c9baa_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/lifetime-sanitizer.cpp`
- Purpose: verifies when Clang emits `llvm.lifetime.start/end` around conditional temporaries under various sanitizers.
- Important symbols/config: `foo(int)` uses comma expression with `n ? X().p : Y().p`; sanitizers include ASan, KASan, MSan, HWASan, memtag-stack; plain build must not emit lifetime intrinsics.
- Dependencies/integration: multiple targets and sanitizer modes; checks conditional-object lifetime marking only in sanitizer-enabled builds.
- Risks/study notes: sanitizer-instrumentation policy test; key behavior is lifetime tracking for temporary storage in conditional expression arms.

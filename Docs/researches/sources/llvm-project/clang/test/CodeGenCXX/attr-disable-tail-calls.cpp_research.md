# Research: sources/llvm-project/clang/test/CodeGenCXX/attr-disable-tail-calls.cpp

Source group: `group-005780-b375d46c8798`
Grouped report: `Docs/researches/groups/group-005780-b375d46c8798_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/attr-disable-tail-calls.cpp`
- Purpose: verifies `[[clang::disable_tail_calls]]` attaches the LLVM function attribute `"disable-tail-calls"="true"` only to annotated methods/declarations.
- Important symbols/config: annotated `B::m1`, declaration-only `B::m4`, and `D::m2` must carry the attribute; unannotated `B::m2`, `B::m3`, and `D::m1` must not.
- Dependencies/integration: covers attribute propagation through overrides and from declarations to emitted definitions.
- Risks: tests function attributes only, not whether generated callsites actually avoid tail-call formation. Good reminder that this is a callee-side IR attribute, not a direct source-level statement property.

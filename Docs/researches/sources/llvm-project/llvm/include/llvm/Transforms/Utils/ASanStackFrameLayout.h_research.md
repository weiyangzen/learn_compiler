# Research: sources/llvm-project/llvm/include/llvm/Transforms/Utils/ASanStackFrameLayout.h

Source group: `group-006246-7bfbddad1351`
Grouped report: `Docs/researches/groups/group-006246-7bfbddad1351_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/ASanStackFrameLayout.h`
- Purpose: declares ASan stack-frame layout helpers used to place local allocas, compute frame metadata, and synthesize shadow bytes for stack poisoning.
- Important symbols: redzone magic constants must stay aligned with compiler-rt runtime values; `ASanStackVariableDescription` is both input/output and carries size/alignment/lifetime/alloca/line/assigned offset; `ASanStackFrameLayout` reports granularity, frame alignment, and total size.
- Dependencies/integration: depends on `AllocaInst`, `SmallVector`, `SmallString`; intended for sanitizer instrumentation passes that must coordinate compile-time layout with ASan runtime decoding (`ComputeASanStackFrameDescription`).
- Risks/study notes: header explicitly allows variable reordering/mutation by layout computation, so callers must not assume stable input order; shadow semantics differ for in-scope vs after-scope state via `GetShadowBytes` vs `GetShadowBytesAfterScope`.

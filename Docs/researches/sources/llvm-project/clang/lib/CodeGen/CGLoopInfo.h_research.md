# Research: sources/llvm-project/clang/lib/CodeGen/CGLoopInfo.h

Source group: `group-004880-59cf1c611a53`
Grouped report: `Docs/researches/groups/group-004880-59cf1c611a53_research.md`

## `sources/llvm-project/clang/lib/CodeGen/CGLoopInfo.h`
- Purpose: defines the loop metadata model (`LoopAttributes`), one active loop record (`LoopInfo`), and the staging/stack API (`LoopInfoStack`) used during IR emission.
- Important symbols/configuration: `LoopAttributes` tracks parallelism, vectorization, unrolling, unroll-and-jam, distribution, pipelining, LICM disable, code alignment, and must-progress; `LoopInfo` stores header block, temporary/final loop metadata, access group, debug locations, parent loop, and optional inner followup metadata; `LoopInfoStack` provides setters plus `push`/`pop`/`InsertHelper`.
- Dependencies/integration: this header is consumed by codegen components that create loop bodies and want automatic loop/access-group metadata on emitted instructions.
- Risks: the staging API is mutable state, so callers must set attributes before the right `push`; several policies are only documented by comments and implemented in the `.cpp`, not enforced here.
- Study notes: the header makes the intended separation clear: stage attributes first, then push/pop concrete loop scopes, then let `InsertHelper` opportunistically annotate instructions and backedges.

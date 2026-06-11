# Research: sources/llvm-project/clang/lib/CodeGen/Targets/BPF.cpp

Source group: `group-004896-9646807e7226`
Grouped report: `Docs/researches/groups/group-004896-9646807e7226_research.md`

## `sources/llvm-project/clang/lib/CodeGen/Targets/BPF.cpp`
- Purpose: minimal BPF ABI lowering with special handling for small aggregates and oversized `_BitInt`.
- Important symbols: `BPFABIInfo::classifyArgumentType`, `classifyReturnType`, `computeInfo`. Aggregates up to 128 bits are coerced into one integer or `[2 x i64]`; larger aggregates and too-wide bitints are indirect.
- Dependencies/integration: uses `DefaultABIInfo` as baseline but overrides aggregate behavior; `BPFTargetCodeGenInfo` is otherwise empty and only installs the ABI object.
- Risks/study notes: return handling is stricter than argument handling: all aggregates return indirectly, even small ones. Caller-extension is relied on for scalar returns, so backend/frontend expectations must stay aligned.

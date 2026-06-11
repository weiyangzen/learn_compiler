# Research: sources/llvm-project/clang/test/CodeGenCXX/speculative-devirt-metadata.cpp

Source group: `group-005794-ac6c95118eb8`
Grouped report: `Docs/researches/groups/group-005794-ac6c95118eb8_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/speculative-devirt-metadata.cpp`
Ensures speculative devirtualization mode emits `llvm.public.type.test`/`llvm.type.test` plus `llvm.assume` before virtual calls when the dynamic type is constrained enough. Key actors are `A`, `B`, internal `D`, and calls `af`, `dg1`, `df1`, `dh1`; the risk is missing or overly-public metadata on hidden/internal types.

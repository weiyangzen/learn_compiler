# Research: sources/llvm-project/clang/test/CodeGen/X86/long-double-config-size.c

Source group: `group-005734-b596ec0bd316`
Grouped report: `Docs/researches/groups/group-005734-b596ec0bd316_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/long-double-config-size.c`
Purpose: verifies `-mlong-double-{64,80,128}` changes IR types for Windows/MSVC targets. Important symbols are global `long double global` and `func(long double)`; checks cover global storage type, function signature, and local `alloca` type/alignment. Integration role: ties frontend type configuration to ABI-visible LLVM IR (`double`, `x86_fp80`, `fp128`). Risk/study note: only Windows triples are covered here, so conclusions are specific to MSVC-mode configuration.

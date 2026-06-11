# Research: sources/llvm-project/clang/test/Driver/ps4-ps5-visibility-dllstorageclass.c

Source group: `group-005817-92a09475cf86`
Grouped report: `Docs/researches/groups/group-005817-92a09475cf86_research.md`

## `sources/llvm-project/clang/test/Driver/ps4-ps5-visibility-dllstorageclass.c`
Purpose: tests the PS4/PS5 defaults and override semantics for `-fvisibility-from-dllstorageclass` and its companion per-storage-class flags. Important configuration includes macro-based lit `DEFINE/REDEFINE` reuse, different defaults for PS4 vs PS5 (`hidden/default` versus `keep/keep` in some positions), unused-argument warnings when the master mode is disabled, and last-option-wins behavior when explicit visibility values are repeated. Integration role: encodes console ABI policy for DLL-storageclass-driven symbol visibility. Risk/study note: this file is dense but valuable for understanding how driver options gate subordinate options.

# Research: sources/llvm-project/clang/test/Preprocessor/preprocess-cpp-output.c

Source group: `group-006028-27ec4e2ae61b`
Grouped report: `Docs/researches/groups/group-006028-27ec4e2ae61b_research.md`

## `sources/llvm-project/clang/test/Preprocessor/preprocess-cpp-output.c`
Purpose: checks how `-x cpp-output` is treated relative to ordinary C preprocessing. The test confirms that already-preprocessed input is not macro-expanded again.

Important symbols/configuration: `#define always_inline __attribute__((always_inline))` and `void __attribute__((always_inline)) foo()` are the minimal reproducer. `EXPANDED` expects nested attribute expansion under normal C preprocessing; `NOT-EXPANDED` expects the original token sequence under `-x cpp-output`.

Dependencies/integration role: exercises preprocessor mode selection rather than target logic. It protects the contract that “cpp-output” is parsed as preprocessed source, not raw source needing macro expansion.

Risks/study notes: small but semantically important for build pipelines that feed preprocessed code back into Clang. The doubled `__attribute__((__attribute__((always_inline))))` in the expanded path is intentional and demonstrates why mode separation matters.

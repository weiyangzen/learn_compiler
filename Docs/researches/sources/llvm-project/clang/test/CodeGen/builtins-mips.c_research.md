# Research: sources/llvm-project/clang/test/CodeGen/builtins-mips.c

Source group: `group-005758-d425bb645330`
Grouped report: `Docs/researches/groups/group-005758-d425bb645330_research.md`

## `sources/llvm-project/clang/test/CodeGen/builtins-mips.c`
- Purpose: CodeGen test for classic MIPS DSP/DSPR2 builtins, verifying lowering to `@llvm.mips.*` intrinsics rather than testing runtime semantics.
- Important setup: requires `mips-registered-target`; run line uses `-target-feature +dspr2`. The file defines small packed vector aliases (`v4i8`, `v2q15`, `v4q7`) and scalar DSP-style types (`q31`, `a64`).
- Important symbols: `foo()` covers DSP Rev 1 and Rev 2 builtin families: saturating add/sub, multiply-accumulate, pack/unpack, shifts, compares, extract/insert DSP register state, loads, and replication/pick helpers. `test_eh_return_data_regno()` separately checks target-specific EH register numbers.
- Dependencies/integration: exercises Clang builtin parsing, target feature gating, vector type handling, and LLVM MIPS DSP intrinsic selection.
- Risks/study notes: constants are chosen to trigger signed/unsigned and saturation-sensitive paths, but the file only asserts intrinsic selection. Good reference when mapping legacy MIPS DSP builtin names to LLVM intrinsic names.

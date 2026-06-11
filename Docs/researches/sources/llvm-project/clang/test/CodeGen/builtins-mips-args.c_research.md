# Research: sources/llvm-project/clang/test/CodeGen/builtins-mips-args.c

Source group: `group-005757-3579f673420f`
Grouped report: `Docs/researches/groups/group-005757-3579f673420f_research.md`

## `sources/llvm-project/clang/test/CodeGen/builtins-mips-args.c`
Purpose: frontend diagnostic test for MIPS DSP builtin argument constraints. It confirms that specific builtin operands must be constant integers and must fall within target-defined ranges.

Important symbols/configuration: `mips-registered-target`, `-triple mips-unknown-linux-gnu`, `-target-feature +dspr2`, and `-fsyntax-only -verify`. The function `foo()` intentionally makes invalid calls to `__builtin_mips_wrdsp`, `__builtin_mips_rddsp`, `__builtin_mips_append`, `__builtin_mips_balign`, `__builtin_mips_precr_sra_ph_w`, `__builtin_mips_precr_sra_r_ph_w`, and `__builtin_mips_prepend`.

Dependencies/integration role: this is a semantic-analysis test, not CodeGen. It exercises Clang’s target builtin metadata for immediate-operand requirements and range checking on MIPS DSP/DSPR2 builtins.

Risks: because it is syntax-only, it says nothing about later lowering once arguments are valid. The coverage is selective and focused on a few immediates. There is also a duplicated `__builtin_mips_prepend(1, 2, -1)` check at the end, which may be intentional redundancy or just copy/paste noise.

Study notes: the visible pattern is two-tier validation: first “must be a constant integer,” then “constant but outside the valid range.”

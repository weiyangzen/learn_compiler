# Research: sources/llvm-project/clang/test/CodeGen/builtins-mips-msa-error.c

Source group: `group-005757-3579f673420f`
Grouped report: `Docs/researches/groups/group-005757-3579f673420f_research.md`

## `sources/llvm-project/clang/test/CodeGen/builtins-mips-msa-error.c`
Purpose: large negative test suite for MIPS MSA builtin argument validation. It enumerates many invalid immediates, invalid lane indices, and invalid memory offsets/alignment constraints and checks that Clang emits the expected diagnostics.

Important symbols/configuration: `mips-registered-target`, `-target-feature +msa -target-feature +fp64`, hard-float ABI, and `-verify`. It includes `<msa.h>` and declares many MSA vector types (`v16i8`, `v8i16`, `v4i32`, `v2i64`, plus unsigned variants). The function `test()` drives a large matrix of invalid builtin calls such as `__msa_addvi_*`, `__msa_bclri_*`, `__msa_copy_*`, `__msa_ld_*`, `__msa_st_*`, `__msa_sat_*`, and `__builtin_msa_ctcmsa`.

Dependencies/integration role: this is the main semantic guardrail test for MSA intrinsic wrappers/macros provided by `msa.h` and recognized by Clang. It verifies immediate-range metadata, signed vs unsigned bounds, lane-count limits, and offset multiple requirements for load/store builtins.

Risks: extremely broad and repetitive, so maintenance cost is high when diagnostics wording changes. It is intentionally frontend-only; it does not prove anything about correct IR generation for valid calls. Because it relies on exact error strings, even benign diagnostic phrasing changes can break it.

Study notes: the file is useful as a compact specification of MSA immediate domains. It also shows how Clang reports negative out-of-range values for unsigned immediates, often after integer conversion as large unsigned numbers like `4294967295`.

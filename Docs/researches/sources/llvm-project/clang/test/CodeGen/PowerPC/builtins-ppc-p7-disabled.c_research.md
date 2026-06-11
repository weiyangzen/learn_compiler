# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-p7-disabled.c

Source group: `group-005171-fa96151dc886`
Grouped report: `Docs/researches/groups/group-005171-fa96151dc886_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-p7-disabled.c`
- Purpose: negative test ensuring unsupported POWER7-era configurations reject `vector __int128` and certain 64-bit-only builtins.
- Configuration: `RUN:` uses `not %clang_cc1` so compilation must fail; one run targets `powerpc64` with `-target-cpu pwr6`, another targets 32-bit `powerpc` with `-target-cpu pwr7`. `FileCheck` matches diagnostics.
- Important symbols: global `vector signed __int128 vslll = {33};`; function `call_p7_builtins` references `__builtin_divwe`, `__builtin_divweu`, `__builtin_divde`, `__builtin_divdeu`, `__builtin_bpermd`, `__builtin_pack_vector_int128`, `__builtin_unpack_vector_int128`.
- Dependencies: diagnostic strings themselves are part of the contract, especially the extended AltiVec requirement message and 32-bit-only availability errors for `__builtin_divde`, `__builtin_divdeu`, and `__builtin_bpermd`.
- Integration role: protects feature gating in the front end so unsupported builtins/types fail early instead of reaching codegen.
- Risks: diagnostic wording changes can break the test; it also mixes two failure modes in one file, so edits must preserve both the type-feature gate and 32-bit target gate.
- Study notes: this complements `builtins-ppc-p7.c` by pinning the invalid side of the availability matrix.

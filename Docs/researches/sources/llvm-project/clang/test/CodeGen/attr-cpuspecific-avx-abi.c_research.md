# Research: sources/llvm-project/clang/test/CodeGen/attr-cpuspecific-avx-abi.c

Source group: `group-005752-f818df424cae`
Grouped report: `Docs/researches/groups/group-005752-f818df424cae_research.md`

## `sources/llvm-project/clang/test/CodeGen/attr-cpuspecific-avx-abi.c`
- Purpose: Verifies that command-line target features remain active for `cpu_specific` multiversioning and prevent ABI mismatches for AVX vector returns.
- Important symbols/configuration: `__m256d` is a 32-byte vector type; the run line enables `-target-feature +avx`. `foo` has `cpu_specific(generic)` and `cpu_specific(core_4th_gen_avx)` variants, with a `cpu_dispatch` declaration on `foo_pd64x4`.
- Dependencies: IR checks focus on per-version function names (`.A`, `.V`) and emitted `"target-features"` / `"tune-cpu"` attributes.
- Integration role: Confirms the generic variant still carries `+avx` from the command line, while the tuned variant adds the broader `core_4th_gen_avx` feature set.
- Risks: If command-line features were dropped when specializing for a CPU, the vector return ABI could become invalid or cause frontend rejection.
- Study notes: The essential point is attribute composition, not dispatch logic: `cpu_specific(generic)` does not mean “strip explicit target features.”

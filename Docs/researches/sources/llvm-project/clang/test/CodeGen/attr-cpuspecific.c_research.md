# Research: sources/llvm-project/clang/test/CodeGen/attr-cpuspecific.c

Source group: `group-005752-f818df424cae`
Grouped report: `Docs/researches/groups/group-005752-f818df424cae_research.md`

## `sources/llvm-project/clang/test/CodeGen/attr-cpuspecific.c`
- Purpose: Main C multiversioning test for `cpu_specific` / `cpu_dispatch`, covering resolver emission, platform-specific lowering, feature ordering, generic fallbacks, parameters/returns, repeated uses, and several past crash/regression scenarios.
- Important symbols/configuration: `ATTR(X)` abstracts GNU vs MSVC spelling; numerous functions exercise single-version, multi-version, shared-attribute, dispatch-before-definition, generic fallback, and parameterized-returning cases. Linux/macOS expect IFUNC aliases/resolvers; Windows expects wrapper functions in COMDAT.
- Dependencies: IR checks reference `__cpu_indicator_init`, `@__cpu_model`, `llvm.trap`, and emitted `"target-features"` / `"tune-cpu"` attributes for CPUs like `ivybridge`, `knl`, `atom`, and `pentium`.
- Integration role: Validates the full codegen contract for x86 function multiversioning: specialized implementations get suffixes (`.S`, `.Z`, `.O`, `.B`, `.A`), dispatch declarations synthesize resolvers, and call sites route through aliases/wrappers correctly on each platform.
- Risks: This code path is highly ABI-sensitive. Regressions can affect resolver ordering, fallback behavior when `generic` is present or absent, musttail preservation on Windows, or duplicate/late declarations such as the crash noted around repeated use of `CpuSpecificNoDispatch`.
- Study notes: The file is best read in slices: early tests establish basic resolver patterns; middle tests cover use-before/after-dispatch ordering and call-site rewriting; later tests validate parameter forwarding, generic suppression rules, and emitted target feature sets.

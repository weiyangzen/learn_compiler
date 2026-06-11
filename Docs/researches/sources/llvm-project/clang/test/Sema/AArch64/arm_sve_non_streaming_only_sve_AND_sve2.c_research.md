# Research: sources/llvm-project/clang/test/Sema/AArch64/arm_sve_non_streaming_only_sve_AND_sve2.c

Source group: `group-006038-0e31ed199ff7`
Grouped report: `Docs/researches/groups/group-006038-0e31ed199ff7_research.md`

## `sources/llvm-project/clang/test/Sema/AArch64/arm_sve_non_streaming_only_sve_AND_sve2.c`
- Purpose: very large Sema guard matrix for `+sve2` non-streaming-only builtins, especially non-temporal gather/scatter memory operations plus histogram and match helpers.
- Key configuration: `%clang_cc1 ... -target-feature +sme -target-feature +sve -target-feature +sve2 -verify=guard`; properties `guard="sve,sve2"`.
- Important symbols: histogram ops (`svhistcnt*`, `svhistseg*`), match ops (`svmatch*`, `svnmatch*`), and extensive load/store families (`svldnt1*`, `svstnt1*`, byte/half/word specializations, base/index/offset variants, signed/unsigned extension forms). The file exercises overloaded names and suffixed names across many pointer and vector element types.
- Dependencies: deep reliance on `<arm_sve.h>` overload rules, scalar/vector type aliases, and Clang attribute semantics for `__arm_streaming` and `__arm_streaming_compatible`.
- Integration role: acts as a stress test for builtin metadata generation. If Clang mis-tags even one `sve2` intrinsic as streaming-safe, one of the negative callsites should expose it.
- Risks: maintenance burden is high because the file is massive and repetitive; failures can be difficult to localize without understanding the naming scheme. Because it is syntax-only, ABI/codegen correctness is out of scope.
- Study notes: good reference for the breadth of ACLE naming patterns: overloaded generic entry points, typed suffixes, addressing-mode suffixes (`base`, `index`, `offset`), and extension markers (`sb`, `sh`, `sw`, `ub`, `uh`, `uw`).

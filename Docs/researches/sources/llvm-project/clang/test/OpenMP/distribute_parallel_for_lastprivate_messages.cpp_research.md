# Research: sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_lastprivate_messages.cpp

Source group: `group-005855-cb50b0b12780`
Grouped report: `Docs/researches/groups/group-005855-cb50b0b12780_research.md`

## `sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_lastprivate_messages.cpp`
- Purpose: semantic/parser diagnostic coverage for `lastprivate` on `#pragma omp distribute parallel for`, including invalid syntax, invalid variable categories, data-sharing conflicts, and class-type restrictions.
- Important symbols/configuration: helper types are crafted to trigger specific rules: `S1` incomplete type, `S2` const object with mutable field and static members, `S3` private assignment operator, `S4`/`S5`/`S6` private constructors, `h` and `A::x` as `threadprivate`. `foomain<I,C>` exercises templated instantiation diagnostics; `expected-error`, `expected-warning`, and `expected-note` comments define the contract.
- Dependencies: uses Clang’s `-verify` harness under both `-fopenmp` and `-fopenmp-simd`, with OpenMP 4.5 and default mode. `omp_default_mem_alloc` is declared only to test `allocate(...)` clause parsing around `lastprivate`.
- Integration role: guards Sema behavior for clause parsing and data-sharing analysis on combined `target`/`teams`/`distribute parallel for`. It checks interactions with `private`, `firstprivate`, references, static members, arrays, const objects, template instantiation, and target mapping warnings for non-trivially-copyable types.
- Risks: dense negative test with many note/error chains; wording changes in diagnostics can break it. Some cases intentionally mix parser recovery and semantic failures on one directive, so failures may cascade if the parser changes.
- Study notes: useful clusters are syntax recovery (`lastprivate`, empty parens, malformed `allocate`), type/category legality (incomplete, const, threadprivate, static shared), and copy semantics (private ctor/private assignment). The warnings about “not trivially copyable and not guaranteed to be mapped correctly” are part of target-offload-specific validation, not generic `lastprivate` rules.

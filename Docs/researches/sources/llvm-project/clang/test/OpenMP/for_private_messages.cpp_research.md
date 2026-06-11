# Research: sources/llvm-project/clang/test/OpenMP/for_private_messages.cpp

Source group: `group-005871-c70391b3544a`
Grouped report: `Docs/researches/groups/group-005871-c70391b3544a_research.md`

## `sources/llvm-project/clang/test/OpenMP/for_private_messages.cpp`
Purpose: negative/diagnostic coverage for `#pragma omp for private(...)` parsing and semantic validation in Clang, with both `-fopenmp` and `-fopenmp-simd` enabled under `-verify`. The file is intentionally full of malformed clauses and illegal privatization cases to pin exact diagnostics.

Important symbols/configuration:
- `// RUN:` lines drive `clang_cc1 -verify` so `expected-error`/`expected-note` comments are the oracle.
- `S1` is forward-declared only; `extern S1 a;` is used to trigger incomplete-type privatization errors.
- `S4`, `S5`, `S6<T>`, `S7<T>` exercise class-member privatization, constructor accessibility, template instantiation, and invalid member expressions like `private(s.a)`.
- `h` and `A::x` are marked `#pragma omp threadprivate(...)` and then reused in `private(...)` to verify rejection.
- `foomain<I,C>` mirrors `main` to ensure diagnostics survive template instantiation and produce the expected instantiation notes.

Dependencies/integration role:
- Depends on Clang’s OpenMP parser, semantic analysis for clause operand classification, access control, incomplete types, reference handling, and threadprivate tracking.
- Integrates with the compiler test harness rather than runtime behavior; this is frontend-only validation.

Risks:
- Diagnostic text is brittle: any wording, access-control note, or template-instantiation formatting change will break the test.
- Some cases intentionally rely on subtle C++ rules, especially private default constructors and current-class member restrictions, so future refactors in Sema OpenMP may change multiple expectations at once.
- The `allocate(...)` malformed clause bundle packs many parser failures into one line; useful for coverage, but harder to localize regressions.

Study notes:
- `private(...)` accepts variables or data members of the current class, not arbitrary expressions (`argv[1]`, ternary expressions, `s.a`).
- Privatization requires a constructible private copy; inaccessible default constructors make class objects invalid in `private`.
- `threadprivate` entities cannot also be privatized on `omp for`.
- The test distinguishes standalone `omp for` clause legality from `omp parallel` behavior and from template-instantiated diagnostics.

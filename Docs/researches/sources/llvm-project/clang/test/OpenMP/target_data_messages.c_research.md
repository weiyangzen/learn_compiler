# Research: sources/llvm-project/clang/test/OpenMP/target_data_messages.c

Source group: `group-005919-19638bf3c3c5`
Grouped report: `Docs/researches/groups/group-005919-19638bf3c3c5_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_data_messages.c`
- Purpose: C-front-end diagnostics for `target data`.
- Important symbols/config:
  - Validates requirement for at least one of `map`/`use_device_ptr`/`use_device_addr` depending on OpenMP version.
  - Rejects `allocate` clause on `target data`, `map(delete: ...)`, `map(release: ...)`, and malformed array sections.
  - Includes control-flow diagnostics around labels/gotos crossing directive regions.
  - `xxx` confirms uninitialized warnings still surface in `map(map)`.
- Dependencies: C-mode parser/sema, version-gated OpenMP rules (`omp45` vs `omp51` verifier prefixes).
- Integration role: user-facing diagnostics regression suite for baseline `target data` syntax/semantics in C.
- Risks: version-dependent expected text; label-scope diagnostics can shift with parser changes.
- Study notes: complements the C++ diagnostics files by covering pure C parsing and versioned clause availability.

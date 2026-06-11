# Research: sources/llvm-project/clang/test/OpenMP/template-specialization.cpp

Source group: `group-006016-eea58376ccb3`
Grouped report: `Docs/researches/groups/group-006016-eea58376ccb3_research.md`

## `sources/llvm-project/clang/test/OpenMP/template-specialization.cpp`
- Purpose: sanity test that OpenMP target mapping works through deep template specialization/instantiation without diagnostics.
- Important symbols/config: template `z<T>::aj()` with `#pragma omp target map(f)`, nested template arguments `ar<as<4>>`, and explicit instantiation `template class z<ar<as<4>>>`.
- Dependencies/integration: hits template substitution, explicit instantiation, and OpenMP mapping analysis together; no FileCheck, only `-verify -fsyntax-only`.
- Risks/study notes: small but useful for name mangling and template-dependent mapped variable handling; absence of diagnostics is the only contract.

# Research: sources/llvm-project/clang/test/CXX/drs/cwg2xx.cpp

Source group: `group-005094-4df97a408e6c`
Grouped report: `Docs/researches/groups/group-005094-4df97a408e6c_research.md`

## `sources/llvm-project/clang/test/CXX/drs/cwg2xx.cpp`
Purpose: large `-verify` suite for CWG 200-299. Important symbols/config: global `size_t`, `static_assert`, `__enable_constant_folding`, and issue namespaces spanning templates, friendship, destructor syntax, exception specs, operator rules, incomplete types, explicit instantiation/specialization, dependent lookup, and access control. Dependencies/integration: broad Sema coverage with some extension diagnostics across language modes; many tests probe historic parser quirks and pre-C++11 rules. Risks/study notes: dense like `cwg1xx.cpp`, with multiple `FIXME`s and some tests reused by later CWGs; useful as a catalogue of older corner cases, especially around templates/destructors/friend declarations.

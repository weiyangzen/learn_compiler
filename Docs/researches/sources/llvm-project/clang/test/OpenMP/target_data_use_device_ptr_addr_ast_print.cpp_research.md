# Research: sources/llvm-project/clang/test/OpenMP/target_data_use_device_ptr_addr_ast_print.cpp

Source group: `group-005919-19638bf3c3c5`
Grouped report: `Docs/researches/groups/group-005919-19638bf3c3c5_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_data_use_device_ptr_addr_ast_print.cpp`
- Purpose: AST-print test for `use_device_ptr` and `use_device_addr` spellings on `target data`.
- Important symbols/config:
  - `SA::func` prints member-qualified expressions like `this->k`, `this->i`, `this->j`, `this->z`, `this->y`.
  - Template `tmain<T>` checks printing for both scalar and pointer template instantiations.
  - `main` checks mixed `use_device_ptr(z)` and `use_device_addr(i, j, k[:i])`.
- Dependencies: AST pretty-printer, OpenMP clause ASTs, member/reference canonicalization.
- Integration role: verifies source regeneration of these clauses, especially with implicit `this->` qualification and array-section syntax.
- Risks: formatting-sensitive, especially comma spacing and `this->` insertion.
- Study notes: pair with the codegen file above to distinguish printed surface syntax from ABI lowering details.

# Research: sources/llvm-project/clang/test/CIR/CodeGen/array.cpp

Source group: `group-005052-e6f12259ac37`
Grouped report: `Docs/researches/groups/group-005052-e6f12259ac37_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/array.cpp`
- Purpose: comprehensive array codegen test covering globals, local initialization, decay, indexing, multidimensional access, `_Complex`, `_BitInt` indices, huge arrays, and constant-copy optimizations.
- Key symbols: many globals (`a` through `h`, `huge`, extern `b`/`bb`) and local functions `func`..`func12`, `array_with_complex_elements`, `boolean_index_access`, `bitint_index_access`, `access_last_element_of_huge_array`.
- Configuration: validates CIR constants (`#cir.const_array`, `#cir.zero`, `#cir.const_record`), memcpy/copy lowering, and parity with classic LLVM.
- Integration role: this is a wide coverage file for array representation and access patterns, including subtle index type conversions and special element types.
- Risks/study notes: notable edge cases are boolean subscripts (`bool_to_int`), signed narrow `_BitInt` sign extension to pointer width, and extremely large constant array extents; some CIR checks appear typoed as `CIR"` in comments, which is likely harmless in FileCheck comments but worth noticing.

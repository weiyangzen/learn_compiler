# Research: sources/llvm-project/clang/test/SemaTemplate/temp_class_spec_blocks.cpp

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/temp_class_spec_blocks.cpp`
Purpose: block-pointer analogue of function-type partial-specialization traits, enabled by `-fblocks`. Key symbols are `is_unary_block` and `is_unary_block_with_same_return_type_as_argument_type`; integration is simple positive coverage with `expected-no-diagnostics`. Study note: it ensures block syntax participates in template partial matching like function pointers.

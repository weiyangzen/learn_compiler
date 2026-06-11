# Research: sources/llvm-project/clang/test/CodeGenCXX/sanitize-dtor-bit-field.cpp

Source group: `group-005794-ac6c95118eb8`
Grouped report: `Docs/researches/groups/group-005794-ac6c95118eb8_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/sanitize-dtor-bit-field.cpp`
MSan use-after-dtor test for bit-field-heavy layouts, confirming `__sanitizer_dtor_callback_fields` uses the correct poisoned byte count and debug line mapping. The interesting study cases are forced alignment gaps, empty bit-field-only structs, and adjacent ordinary subobjects around bit-fields.

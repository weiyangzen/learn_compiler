# Research: sources/llvm-project/clang/test/DebugInfo/CXX/lambda-capture-packs.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/lambda-capture-packs.cpp`
Purpose: extensive C++26 debug-info regression for lambda capture packs, structured bindings, `this`, and mixed local captures. Key symbols are `capture_pack`, `capture_pack_and_locals`, `Foo::capture_pack_and_this`, `capture_binding_and_param_pack`, and many `args/params/es` member checks. Study note: this is the key file here for how Clang models pack-expanded captures as repeated `DW_TAG_member` entries.

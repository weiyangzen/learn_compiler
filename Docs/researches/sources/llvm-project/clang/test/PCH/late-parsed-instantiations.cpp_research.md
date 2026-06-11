# Research: sources/llvm-project/clang/test/PCH/late-parsed-instantiations.cpp

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/late-parsed-instantiations.cpp`
Purpose: regression for late-parsed template instantiations with lambdas under delayed template parsing and PCH. Important symbols are `Trans_NS_WTF_RefPtr`, `visit`, `ArrayBuffer::data()`, and inner lambda `[](auto buffer) -> char { buffer->data(); }` with expected non-void-return warnings during instantiation. Dependencies/integration: delayed parsing, lambda instantiation, and diagnostic note chains. Risk/study note: especially sensitive on targets that tweak default FP options, hence extra i686 run.

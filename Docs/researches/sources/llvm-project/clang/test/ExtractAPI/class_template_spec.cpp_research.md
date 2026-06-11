# Research: sources/llvm-project/clang/test/ExtractAPI/class_template_spec.cpp

Source group: `group-005821-fe87a50a23da`
Grouped report: `Docs/researches/groups/group-005821-fe87a50a23da_research.md`

## `sources/llvm-project/clang/test/ExtractAPI/class_template_spec.cpp`
Lit regression for `-extract-api` on a primary class template plus full specialization. It verifies two SGF symbols with stable C++ USRs (`c:@ST>1#T@Foo`, `c:@S@Foo>#I`), template/generic fragments, and no relationship edges; dependency chain is `split-file` + `%clang_cc1` + `sed` generator normalization + `diff`. Risk/study note: line/column offsets, `formatVersion`, and exact `precise` encodings make the test brittle but valuable for specialization serialization.

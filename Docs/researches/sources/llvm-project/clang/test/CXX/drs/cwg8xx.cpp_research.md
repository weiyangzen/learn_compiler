# Research: sources/llvm-project/clang/test/CXX/drs/cwg8xx.cpp

Source group: `group-005096-fd7471c722b4`
Grouped report: `Docs/researches/groups/group-005096-fd7471c722b4_research.md`

## `sources/llvm-project/clang/test/CXX/drs/cwg8xx.cpp`
- Short DR test file covering CWG 820, 873, and 882 across C++98 through C++2c. It checks `export` template handling before and after modules, deleted explicit specializations of forwarding-reference templates, and the rule that `main` cannot be deleted.
- Key symbols are `cwg820::B` / `f`, `cwg873::f(int&)` / `f(int&&)`, and the deleted `main`. Dependencies are the `-verify` directive sets and standard-version feature gates; study focus is how the same syntax moves from “unsupported extension” warnings to module-interface hard errors in C++20+.

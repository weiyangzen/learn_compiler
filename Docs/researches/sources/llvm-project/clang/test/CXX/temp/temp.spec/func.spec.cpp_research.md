# Research: sources/llvm-project/clang/test/CXX/temp/temp.spec/func.spec.cpp

Source group: `group-005100-ca82a228f4b1`
Grouped report: `Docs/researches/groups/group-005100-ca82a228f4b1_research.md`

## `sources/llvm-project/clang/test/CXX/temp/temp.spec/func.spec.cpp`
Access-control conformance test for explicit specializations / explicit instantiations under `[temp.spec]` 13.9/6. Key fixtures are `A`/`E`, many `func*` templates, and `StealClass`; the file distinguishes where private/protected names are permitted in declarators versus still rejected in bodies, default arguments, and related subcontexts, with `expected-error` markers encoding the intended Sema behavior.

# Research: sources/llvm-project/clang/test/CXX/special/class.copy/p8-cxx11.cpp

Source group: `group-005098-b87fb3ecdea2`
Grouped report: `Docs/researches/groups/group-005098-b87fb3ecdea2_research.md`

## `sources/llvm-project/clang/test/CXX/special/class.copy/p8-cxx11.cpp`
- Purpose: no-diagnostics C++11 test for the form of implicitly-declared copy constructors (`const X&` vs `X&`) depending on subobject copy constructors.
- Key symbols: `ConstCopy`, `NonConstCopy`, deleted and implicitly deleted variants, aggregate cases `A`..`G`, and friend declarations inside `Test` that only parse if the inferred constructor signature is correct. Integration role is semantic construction of implicit copy ctor types; risk/study: virtual bases, deleted members, and move-only members all affect whether copy becomes non-const.

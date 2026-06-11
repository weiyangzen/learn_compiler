# Research: sources/llvm-project/clang/test/SemaTemplate/explicit-specialization-member.cpp

Source group: `group-006094-6a74ef2acbdf`
Grouped report: `Docs/researches/groups/group-006094-6a74ef2acbdf_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/explicit-specialization-member.cpp`
Purpose: tests explicit specialization of class-template members, nested members, member templates, static members, and C++17 inline variable/member specializations. Key symbols are `X0<char>::f0/f1`, `PR12331::S<int>::U`, `PR18246::Baz<T>::bar<0>`, and `PR41607::Outer`; integration is specialization legality checking, with risk in distinguishing specialization of unspecialized members from legal specializations of already specialized contexts.

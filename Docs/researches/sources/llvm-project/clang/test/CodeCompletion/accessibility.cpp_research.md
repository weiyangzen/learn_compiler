# Research: sources/llvm-project/clang/test/CodeCompletion/accessibility.cpp

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/CodeCompletion/accessibility.cpp`
Broad accessibility matrix for code completion across `this`, temporary objects, qualified base access, unrelated qualifiers, nested classes, and multiply inherited accessible/inaccessible bases. Key symbols are `X`, `Unrelated`, `Outer::Inner`, `Accessible`, `Inaccessible`, and the expected `InBase`/`Inaccessible` annotations; this file is effectively the main behavioral spec for access-sensitive member completion.

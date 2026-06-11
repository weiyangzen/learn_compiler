# Research: sources/llvm-project/clang/test/CodeGenCXX/dso-local-executable.cpp

Source group: `group-005786-b89c537bfddc`
Grouped report: `Docs/researches/groups/group-005786-b89c537bfddc_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/dso-local-executable.cpp`

- Purpose: ensures Clang marks executable-local entities as `dso_local` under static relocation, `-fno-plt`, and MinGW/Cygwin, including vtables, RTTI, constructors, guard vars, and template instantiations.
- Important symbols/config: classes `C`, `HasVTable`, `test2::bar<T>`; checks compare `STATIC`, `NOPLT`, and `MINGW` prefixes.
- Dependencies/integration: exercises linkage and locality decisions for emitted COMDATs, static locals, guard variables, and explicit instantiation declarations in executable builds.
- Risks/study notes: the interesting behavior is target-dependent: some entities are `available_externally dso_local`, some remain plain `available_externally`, and MinGW differs from ELF in spots. Study with an eye on “call locality” vs “linkage kind”.

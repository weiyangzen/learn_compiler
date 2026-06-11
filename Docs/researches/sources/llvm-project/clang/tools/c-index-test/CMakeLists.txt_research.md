# Research: sources/llvm-project/clang/tools/c-index-test/CMakeLists.txt

Source group: `group-006097-8a6e216702aa`
Grouped report: `Docs/researches/groups/group-006097-8a6e216702aa_research.md`

## `sources/llvm-project/clang/tools/c-index-test/CMakeLists.txt`
- Purpose: build recipe for the libclang API exerciser `c-index-test`.
- Important symbols/configuration: compiles mixed C/C++ sources, forces `c-index-test.c` to `-std=gnu89` outside MSVC, optionally suppresses Clang’s `-Wno-c11-extensions`, and chooses static vs shared libclang link sets.
- Dependencies/integration: links either `libclang_static` plus Clang internals or shared `libclang` plus supporting Clang libs; optionally links `LibXml2::LibXml2`; installs the binary when toolchain-only mode is off.
- ABI/binary-tooling relevance: static vs shared linkage materially changes binary composition and likely test coverage of the C API packaging.
- Risks/study notes: the mixed-language build and conditional link topology are part of the tool’s test surface, not just build plumbing.

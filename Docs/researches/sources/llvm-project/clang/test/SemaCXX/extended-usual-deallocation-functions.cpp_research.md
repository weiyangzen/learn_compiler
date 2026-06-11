# Research: sources/llvm-project/clang/test/SemaCXX/extended-usual-deallocation-functions.cpp

Source group: `group-006073-b0c1ccc398ae`
Grouped report: `Docs/researches/groups/group-006073-b0c1ccc398ae_research.md`

## `sources/llvm-project/clang/test/SemaCXX/extended-usual-deallocation-functions.cpp`
Purpose: regression test for delete-expression overload selection when aligned, sized, and destroying delete forms are treated as usual deallocation functions, including extension behavior before C++17. Symbols/config: synthetic `std::align_val_t`, `std::destroying_delete_t`, macro `HAS_ALIGN`, and classes `A`-`E` with deleted `operator delete` variants; RUN lines vary dialect plus `-fsized-deallocation` / `-faligned-allocation`. Dependencies/integration: relies on `-verify` notes/errors to pin which deleted overload is selected under each language mode. Risks/study: the `FIXME` documents open policy around enabling destroying delete in older dialects; `alignas(128)` cases are the key place where alignment support changes the chosen deallocator.

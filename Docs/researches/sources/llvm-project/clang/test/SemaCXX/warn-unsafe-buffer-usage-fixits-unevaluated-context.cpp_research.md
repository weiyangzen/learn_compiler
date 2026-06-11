# Research: sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-fixits-unevaluated-context.cpp

Source group: `group-006084-f5455fd44930`
Grouped report: `Docs/researches/groups/group-006084-f5455fd44930_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-fixits-unevaluated-context.cpp`
Purpose: ensures fix-its can still rewrite unsafe pointer dereference/access/reference uses inside some unevaluated contexts (`typeid(foo(*p))`, `_Generic`, `typeid(bar(p))`). It also catalogs many unevaluated contexts currently not handled (`sizeof`, raw `typeid(*p)`, `decltype`, `noexcept`, generic associations). Integration role is matching context-sensitive fixable gadgets against non-runtime expression sites. Study note: the bottom half is a useful inventory of matcher limitations.

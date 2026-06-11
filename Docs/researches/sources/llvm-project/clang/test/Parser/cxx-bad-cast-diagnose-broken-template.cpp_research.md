# Research: sources/llvm-project/clang/test/Parser/cxx-bad-cast-diagnose-broken-template.cpp

Source group: `group-006020-242bef7ac6f4`
Grouped report: `Docs/researches/groups/group-006020-242bef7ac6f4_research.md`

## `sources/llvm-project/clang/test/Parser/cxx-bad-cast-diagnose-broken-template.cpp`
- Purpose: ensure a broken trait instantiation does not hide the real diagnostic for `throw Exception("some error")`.
- Key items: `StringTrait<const char[N]>` has bad `MissingIntT`; `String(T&, typename StringTrait<T>::CharType=0)`; `Exception(String const&)`.
- Role / risks / notes: parser/sema should still diagnose illegal functional-style cast to `Exception`, not derail on unrelated template damage.

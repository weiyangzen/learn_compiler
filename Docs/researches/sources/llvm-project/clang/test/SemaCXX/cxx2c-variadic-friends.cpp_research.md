# Research: sources/llvm-project/clang/test/SemaCXX/cxx2c-variadic-friends.cpp

Source group: `group-006070-e3f876172867`
Grouped report: `Docs/researches/groups/group-006070-e3f876172867_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx2c-variadic-friends.cpp`
- Purpose: tests C++2c variadic friend declarations for types and template instantiations.
- Important symbols: `X<Pack...> { friend Pack...; }`, `Y { friend A, B, C; }`, `Z::Inner` with `friend Template<Pack>...`, `Passkey<Ts...>`, and friend packs over base-class receivers.
- Dependencies/configuration: `-std=c++2c`, `-verify`.
- Integration role: ensures friendship expansion works over packs and integrates with access checking in ordinary and template-heavy cases.
- Risks/study notes: study `Dispatcher` and `Passkey` for realistic use; errors mostly show up as failed access control rather than template matching.

# Research: sources/llvm-project/clang/test/Lexer/size_t-literal.cpp

Source group: `group-005836-e5a8f6fca53e`
Grouped report: `Docs/researches/groups/group-005836-e5a8f6fca53e_research.md`

## `sources/llvm-project/clang/test/Lexer/size_t-literal.cpp`
- Purpose/integration: comprehensive C++23 lexer/parser test for the `z` / `uz` size-suffix on integer literals, including preprocessor evaluation, case permutations, separators, and invalid combinations.
- Risks/study notes: especially valuable because it covers signedness semantics and rejects interactions with `l`, `ll`, floating literals, and repeated suffixes.

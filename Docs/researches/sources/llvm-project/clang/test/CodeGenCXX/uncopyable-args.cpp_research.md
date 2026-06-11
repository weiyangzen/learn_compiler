# Research: sources/llvm-project/clang/test/CodeGenCXX/uncopyable-args.cpp

Source group: `group-005796-cf5e6752faae`
Grouped report: `Docs/researches/groups/group-005796-cf5e6752faae_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/uncopyable-args.cpp`
Purpose: exhaustively test ABI rules for by-value passing of aggregates whose copy/move constructors are trivial, deleted, defaulted, or implicitly deleted, across Itanium old/new ABI modes, PS4/PS5, and Win64 MSVC versions. Namespaces like `trivial`, `move_ctor`, `all_deleted`, `two_copy_ctors`, and `implicitly_deleted_copy_ctor` verify whether calls pass scalars directly or indirect `ptr noundef dead_on_return`. This is a dense ABI policy matrix; the main study note is that constructor availability and triviality affect call ABI independently of source-level brace initialization legality.

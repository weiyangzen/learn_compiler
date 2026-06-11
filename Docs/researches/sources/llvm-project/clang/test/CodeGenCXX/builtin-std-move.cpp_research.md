# Research: sources/llvm-project/clang/test/CodeGenCXX/builtin-std-move.cpp

Source group: `group-005782-3e53439eb61b`
Grouped report: `Docs/researches/groups/group-005782-3e53439eb61b_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/builtin-std-move.cpp`
- Purpose: tests frontend recognition of `std::move`-family builtins without emitting calls to library templates in normal use.
- Key pieces: custom `std::move`, `move_if_noexcept`, `forward`, `forward_like`, `as_const`, global reference initializers, runtime `test(T&)`, address-taking in `use_address`, and a non-builtin overload `move(U,U,T)`.
- Integration / risks / study notes: confirms constant initialization and runtime forwarding both collapse to reference casts, while taking the function address still forces instantiation and emission; main risk is accidental overmatching or undermatching of recognized standard names.

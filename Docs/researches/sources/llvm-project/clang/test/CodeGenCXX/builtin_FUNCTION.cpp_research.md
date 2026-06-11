# Research: sources/llvm-project/clang/test/CodeGenCXX/builtin_FUNCTION.cpp

Source group: `group-005782-3e53439eb61b`
Grouped report: `Docs/researches/groups/group-005782-3e53439eb61b_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/builtin_FUNCTION.cpp`
- Purpose: checks `__builtin_FUNCTION()` behavior in globals, functions, default arguments, and template-dependent contexts.
- Key pieces: `test_default_arg`, `global/global_two/global_three`, `test_func_one/two`, `do_default_arg_test`, and template `use_decltype_template`.
- Integration / risks / study notes: verifies empty string at global scope, proper function-name strings in function scope, and `const char*` type in `decltype`; brittle to exact emitted strings and mangling.

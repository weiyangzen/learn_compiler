# Research: sources/llvm-project/clang/test/CodeGenCXX/dso-handle-custom.cpp

Source group: `group-005786-b89c537bfddc`
Grouped report: `Docs/researches/groups/group-005786-b89c537bfddc_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/dso-handle-custom.cpp`

- Purpose: checks that a user-provided `__dso_handle` is honored, including hidden visibility, and is used for `__cxa_atexit` registration of a global destructor.
- Important symbols/config: global `A a;`, custom `void *__dso_handle = &__dso_handle;`, optional `HIDDEN` mode, and `use_dso_handle()` to force an ordinary reference.
- Dependencies/integration: targets Itanium C++ ABI destructor registration on Linux, verifying CodeGen for `__cxx_global_var_init` and symbol visibility.
- Risks/study notes: this is ABI plumbing, not front-end semantics; the self-referential initializer is intentional and worth remembering because it proves Clang does not synthesize its own incompatible handle.

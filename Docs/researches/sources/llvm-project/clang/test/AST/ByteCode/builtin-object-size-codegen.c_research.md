# Research: sources/llvm-project/clang/test/AST/ByteCode/builtin-object-size-codegen.c

Source group: `group-005011-5e3a9dc05bfb`
Grouped report: `Docs/researches/groups/group-005011-5e3a9dc05bfb_research.md`

## `sources/llvm-project/clang/test/AST/ByteCode/builtin-object-size-codegen.c`
- Purpose: IR codegen test for `__builtin_object_size` and `pass_object_size` parameters in C mode.
- Important symbols/configuration: `PS(N)` macro for `__attribute__((pass_object_size(N)))`, four wrappers `ObjectSize0..3`, `struct Foo`, and call sites expecting concrete size arguments in IR. `foo` exercises a prior crash on `void`-typed array subscripting.
- Dependencies/integration: `%clang_cc1 -emit-llvm` piped to `FileCheck`; runs with and without new interpreter on Darwin x86_64 triple.
- Risks/study notes: verifies frontend lowering rather than constexpr semantics. Sensitive to ABI/layout math: `&t[1]` should materialize object sizes like `360` and field-offset-derived `36`.

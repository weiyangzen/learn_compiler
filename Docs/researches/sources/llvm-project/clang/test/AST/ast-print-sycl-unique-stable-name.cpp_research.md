# Research: sources/llvm-project/clang/test/AST/ast-print-sycl-unique-stable-name.cpp

Source group: `group-005032-fa165dc8303b`
Grouped report: `Docs/researches/groups/group-005032-fa165dc8303b_research.md`

## `sources/llvm-project/clang/test/AST/ast-print-sycl-unique-stable-name.cpp`
Checks AST printing for `__builtin_sycl_unique_stable_name` in templates and instantiated specializations under `-fsycl-is-device`. Important symbols are `WrappedInTemplate`, `Type`, and dependent forms `T`, `typename T::type`, `decltype(t.foo())`; role is to ensure printer preserves dependent spelling before and after instantiation.

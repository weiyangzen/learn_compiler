# Research: sources/llvm-project/clang/test/Modules/Inputs/gmodules-preferred-name-alias.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/gmodules-preferred-name-alias.h`
Defines forward `Foo`, alias `Bar = Foo<T>`, then `[[clang::preferred_name(Bar<T>)]] Foo`, and `Baz` containing `Foo<char>`. Role is preferred-name debug/import test using alias templates.

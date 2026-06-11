# Research: sources/llvm-project/clang/test/Index/print-type.cpp

Source group: `group-005831-0993c43c1d7e`
Grouped report: `Docs/researches/groups/group-005831-0993c43c1d7e_research.md`

## `sources/llvm-project/clang/test/Index/print-type.cpp`
Purpose: C++ counterpart to `print-type.c`, covering templates, aliases, dependent arrays, member pointers, namespace-qualified elaborated types, `auto`/`decltype(auto)`, anonymous members, inline namespaces, and template-argument reporting. It is one of the densest libclang type-printing regression files in this group.

Important symbols/configuration: namespaces `outer`/`inner`, templates `Foo`, `Baz`, `Qux`, overloaded `tbar`, `Blob`, `TypeAlias`, `Specialization`, alias chains, anonymous members in `X`, anonymous namespace, and `InlineNS`. Dependencies are libclang `-test-print-type`, C++14 type deduction, template canonicalization, and rich cursor metadata such as `templateargs/N`, `pointeetype`, `nbFields`, `isInlineNamespace`. Risk is high because many advanced language features are asserted textually.

Study notes: several declarations are intentionally invalid or odd (`void c;`, `plopplop;`) in `CrashTest`, indicating the file also protects crash recovery while still requiring later declarations to print.

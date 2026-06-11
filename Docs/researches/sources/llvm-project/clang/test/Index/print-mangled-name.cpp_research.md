# Research: sources/llvm-project/clang/test/Index/print-mangled-name.cpp

Source group: `group-005831-0993c43c1d7e`
Grouped report: `Docs/researches/groups/group-005831-0993c43c1d7e_research.md`

## `sources/llvm-project/clang/test/Index/print-mangled-name.cpp`
Purpose: verify the singular mangled-name query for overloaded functions and `extern "C"` naming across Itanium, Mach-O, and Microsoft targets. It also checks that plain struct declarations have no mangled name.

Important symbols/configuration: overloads of `foo`, `struct S`, `foo(S, S&)`, and `extern "C" int foo(int);`, with three target-specific PCH runs and `-test-print-mangle`. Dependencies are target ABI mangling and language linkage rules. Risk is medium: overload sets and C linkage are standard places where mangling APIs regress.

Study notes: the `StructDecl ... mangled=]` checks intentionally assert “no mangled symbol” for record declarations.

# Research: sources/llvm-project/clang/test/CodeGenCXX/default_calling_conv.cpp

Source group: `group-005784-ff3c0defd29d`
Grouped report: `Docs/researches/groups/group-005784-ff3c0defd29d_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/default_calling_conv.cpp`
Purpose: validates `-fdefault-calling-conv` and related target options across x86, Windows entry points, explicit attributes, lambdas, members, variadics, and m68k `rtdcall`. Important symbols are `test1`..`test7`, class `A::test_member`, `main/wmain/WinMain/wWinMain/DllMain`, and multiple check prefixes keyed by target/flag combination. Risk: entirely ABI-driven; variadic exceptions and Windows special-entry-point conventions are the interesting edge cases.

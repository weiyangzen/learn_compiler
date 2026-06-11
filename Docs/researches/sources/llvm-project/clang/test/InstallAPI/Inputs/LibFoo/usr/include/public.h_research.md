# Research: sources/llvm-project/clang/test/InstallAPI/Inputs/LibFoo/usr/include/public.h

Source group: `group-005832-0e8a67dcc5e5`
Grouped report: `Docs/researches/groups/group-005832-0e8a67dcc5e5_research.md`

## `sources/llvm-project/clang/test/InstallAPI/Inputs/LibFoo/usr/include/public.h`
Purpose: simpler public aliasing header than `foo.h`. It includes `macro_defs.h`, defines `PLATFORM_ALIAS(sym)` as `__asm("_" __STRING(sym) DARWIN LINUX)`, and declares `extern int foo() PLATFORM_ALIAS(foo);`. Study note: unlike `foo.h`, there is no conditional `FOO` library prefix, so only platform suffix macros affect the symbol.

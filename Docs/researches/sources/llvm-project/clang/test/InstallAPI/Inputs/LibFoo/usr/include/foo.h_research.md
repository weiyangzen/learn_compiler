# Research: sources/llvm-project/clang/test/InstallAPI/Inputs/LibFoo/usr/include/foo.h

Source group: `group-005832-0e8a67dcc5e5`
Grouped report: `Docs/researches/groups/group-005832-0e8a67dcc5e5_research.md`

## `sources/llvm-project/clang/test/InstallAPI/Inputs/LibFoo/usr/include/foo.h`
Purpose: public C header testing macro-driven symbol aliasing for InstallAPI. Key configuration is conditional macro `FOO`, stringization via `__STRING`, and `PLATFORM_ALIAS(sym)` expanding to `__asm("_" FOO __STRING(sym) DARWIN LINUX)` on `extern int foo()`. Dependencies are `macro_defs.h` plus predefines like `Foo`, `Darwin`, `NONDarwin`; study note: this is ABI-sensitive because macro combinations change the exported symbol name.

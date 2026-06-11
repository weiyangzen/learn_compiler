# Research: sources/llvm-project/clang/test/Analysis/Inputs/system-header-simulator.h

Source group: `group-005035-233998162bcf`
Grouped report: `Docs/researches/groups/group-005035-233998162bcf_research.md`

## `sources/llvm-project/clang/test/Analysis/Inputs/system-header-simulator.h`
Generic C system-header simulator for analyzer tests. It declares stdio/string/memory/process/signal APIs, pthread TLS, sqlite callback shapes, CoreGraphics/XPC hooks, fake system escape functions, fork/exec family, and constants/macros like `NULL`, `EOF`, `offsetof`; many tests depend on these exact signatures and `__noreturn__` attributes. Risk is mixed real and fake APIs in one header, so only analyzer-facing behavior is meaningful.

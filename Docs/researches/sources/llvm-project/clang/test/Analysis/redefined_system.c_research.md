# Research: sources/llvm-project/clang/test/Analysis/redefined_system.c

Source group: `group-005045-4f4465489b93`
Grouped report: `Docs/researches/groups/group-005045-4f4465489b93_research.md`

## `sources/llvm-project/clang/test/Analysis/redefined_system.c`
Purpose: crash-resistance test for analyzer modeling when user code redefines names that normally correspond to modeled system/library functions. It ensures the analyzer does not mis-handle ordinary user declarations named `memmove`, `malloc`, `system`, etc.

Important symbols/configuration: local prototypes intentionally shadow standard names with incompatible signatures returning `char`. `foo()` calls all of them in one expression.

Dependencies/integration role: depends on `osx`, `unix`, `core`, and `optin.taint` checkers, i.e. subsystems that often special-case library calls. The test proves name-based modeling does not blindly assume system semantics without verifying declarations.

Risks/study notes: there are no diagnostics by design; failure mode is likely a crash or spurious modeling. This is a pure robustness canary.

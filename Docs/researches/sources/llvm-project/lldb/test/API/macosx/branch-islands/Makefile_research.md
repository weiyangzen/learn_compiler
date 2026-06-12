# Research: sources/llvm-project/lldb/test/API/macosx/branch-islands/Makefile

## Purpose
Build recipe for Darwin branch-island stepping. It defines how the LLDB API test harness compiles or packages the local fixture before the Python/Lua test runs.

## Important APIs/Data Structures
File size: 16 lines. Make variables: C_SOURCES, CFLAGS_EXTRAS Make targets/rules: C_SOURCES, CFLAGS_EXTRAS, a.out, %.o.

## Control Flow
The LLDB test harness includes this recipe through `Makefile.rules`. Variable assignments select sources, flags, dylibs, dSYM generation, stripping, symlinks, or bundle packaging; explicit targets run before the Python test launches or inspects the artifact.

## Dependencies
shared LLDB API `Makefile.rules`; Darwin/macOS platform behavior.

## Integration Points
Same-directory listed companions: TestBranchIslands.py, foo.c, main.c, padding1.s, padding2.s, padding3.s, padding4.s. It is consumed by `self.build()` from the associated test driver and shapes the executable, dylib, dSYM, corefile, or bundle inspected later.

## Risks
tool availability and artifact paths must match Python expectations.

## Test/Build Signals
successful `self.build()` and presence of declared artifacts.

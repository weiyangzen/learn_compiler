# Research: sources/llvm-project/lldb/test/API/linux/mix-dwo-and-regular-objects/Makefile

## Purpose
Build recipe for mixed split-DWARF and regular DWARF debugging. It defines how the LLDB API test harness compiles or packages the local fixture before the Python/Lua test runs.

## Important APIs/Data Structures
File size: 4 lines. Make variables: C_SOURCES Make targets/rules: C_SOURCES, a.o.

## Control Flow
The LLDB test harness includes this recipe through `Makefile.rules`. Variable assignments select sources, flags, dylibs, dSYM generation, stripping, symlinks, or bundle packaging; explicit targets run before the Python test launches or inspects the artifact.

## Dependencies
shared LLDB API `Makefile.rules`; Linux platform behavior.

## Integration Points
Same-directory listed companions: TestMixedDwarfBinary.py, a.c, b.c. It is consumed by `self.build()` from the associated test driver and shapes the executable, dylib, dSYM, corefile, or bundle inspected later.

## Risks
tool availability and artifact paths must match Python expectations.

## Test/Build Signals
successful `self.build()` and presence of declared artifacts.

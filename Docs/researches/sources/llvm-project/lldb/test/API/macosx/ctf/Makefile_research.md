# Research: sources/llvm-project/lldb/test/API/macosx/ctf/Makefile

## Purpose
Build recipe for Compact C Type Format symbol loading. It defines how the LLDB API test harness compiles or packages the local fixture before the Python/Lua test runs.

## Important APIs/Data Structures
File size: 35 lines. Make variables: C_SOURCES, MAKE_DSYM Make targets/rules: C_SOURCES, MAKE_DSYM, all, a.ctf YAML top-level keys: all.

## Control Flow
The LLDB test harness includes this recipe through `Makefile.rules`. Variable assignments select sources, flags, dylibs, dSYM generation, stripping, symlinks, or bundle packaging; explicit targets run before the Python test launches or inspects the artifact.

## Dependencies
shared LLDB API `Makefile.rules`; Darwin/macOS platform behavior; pointer authentication / arm64e support; Darwin dSYM generation/loading; ctfconvert and objcopy tooling.

## Integration Points
Same-directory listed companions: TestCTF.py, test.c. It is consumed by `self.build()` from the associated test driver and shapes the executable, dylib, dSYM, corefile, or bundle inspected later.

## Risks
tool availability and artifact paths must match Python expectations.

## Test/Build Signals
successful `self.build()` and presence of declared artifacts.

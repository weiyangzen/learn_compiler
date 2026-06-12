# Research: sources/llvm-project/lldb/test/API/macosx/find-app-in-bundle/Makefile

## Purpose
Build recipe for macOS app bundle executable discovery. It defines how the LLDB API test harness compiles or packages the local fixture before the Python/Lua test runs.

## Important APIs/Data Structures
File size: 13 lines. Make variables: C_SOURCES, EXE Make targets/rules: C_SOURCES, EXE, all, TestApp.app/Contents/MacOS/TestApp, clean YAML top-level keys: all, clean.

## Control Flow
The LLDB test harness includes this recipe through `Makefile.rules`. Variable assignments select sources, flags, dylibs, dSYM generation, stripping, symlinks, or bundle packaging; explicit targets run before the Python test launches or inspects the artifact.

## Dependencies
shared LLDB API `Makefile.rules`; Darwin/macOS platform behavior; Darwin dSYM generation/loading.

## Integration Points
Same-directory listed companions: TestFindAppInBundle.py, main.c. It is consumed by `self.build()` from the associated test driver and shapes the executable, dylib, dSYM, corefile, or bundle inspected later.

## Risks
tool availability and artifact paths must match Python expectations.

## Test/Build Signals
successful `self.build()` and presence of declared artifacts.

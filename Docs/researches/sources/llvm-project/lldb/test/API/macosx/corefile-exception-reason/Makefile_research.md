# Research: sources/llvm-project/lldb/test/API/macosx/corefile-exception-reason/Makefile

## Purpose
Build recipe for Darwin corefile exception reason reporting. It defines how the LLDB API test harness compiles or packages the local fixture before the Python/Lua test runs.

## Important APIs/Data Structures
File size: 3 lines. Make variables: CXX_SOURCES.

## Control Flow
The LLDB test harness includes this recipe through `Makefile.rules`. Variable assignments select sources, flags, dylibs, dSYM generation, stripping, symlinks, or bundle packaging; explicit targets run before the Python test launches or inspects the artifact.

## Dependencies
shared LLDB API `Makefile.rules`; Darwin/macOS platform behavior.

## Integration Points
Same-directory listed companions: TestCorefileExceptionReason.py, main.cpp. It is consumed by `self.build()` from the associated test driver and shapes the executable, dylib, dSYM, corefile, or bundle inspected later.

## Risks
corefile register/memory fixtures must stay synchronized with expected values; tool availability and artifact paths must match Python expectations.

## Test/Build Signals
successful `self.build()` and presence of declared artifacts.

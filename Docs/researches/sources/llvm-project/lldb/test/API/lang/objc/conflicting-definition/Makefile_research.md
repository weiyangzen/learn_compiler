# Research: sources/llvm-project/lldb/test/API/lang/objc/conflicting-definition/Makefile

## Purpose
This Makefile configures the LLDB API-test build for the conflicting definition fixture. Its purpose is to describe which local sources, language mode, libraries, dylibs, frameworks, or shared test rules are used before the Python harness runs.

## Important APIs and Data Structures
The important data structures are make variables and included rule fragments. Local assignments include `LD_EXTRAS := -lobjc -framework Foundation -L. -lTest -lTestExt`, `OBJC_SOURCES := main.m`, `DYLIB_ONLY = YES DYLIB_NAME=Test DYLIB_OBJC_SOURCES=Test/Test.m \`, `LD_EXTRAS = "-lobjc -framework Foundation" \`, `CFLAGS_EXTRAS = -I$(SRCDIR)`, `DYLIB_ONLY = YES DYLIB_NAME=TestExt DYLIB_OBJC_SOURCES=TestExt/TestExt.m \`, `LD_EXTRAS = "-lobjc -framework Foundation -lTest -L." \`. Included build fragments are `Makefile.rules`. These values are the contract consumed by LLDB's shared test make infrastructure.

## Control Flow
There is no runtime control flow in this file. The LLDB test runner invokes the directory build, this Makefile contributes variable values, and the shared rules compile/link the debuggee artifact that later becomes the debugger target.

## Dependencies
Same-directory listed companions: `TestConflictingDefinition.py`. The file also depends on the shared make include path named above and on the variable conventions visible in this file, such as source-list, dylib, framework, standard, and linker-extra variables when present.

## Integration Points
This file connects the source fixture to the LLDB API harness by determining the binary topology and compile settings. It controls whether debugger behavior is observed in a single executable, multiple translation units, a dylib/framework boundary, or a specific language-standard configuration.

## Risks
Small build-variable edits can change symbol visibility, debug information, ABI layout, or language parsing mode without changing the Python assertions. Missing companion sources or changed linker extras can turn a debugger-semantics test into a build failure.

## Test and Build Signals
The primary build signal is successful compilation and linking through the LLDB test make rules. The downstream test signal is that the associated Python harness can create targets, set breakpoints, and observe the expected symbols or runtime behavior in the artifact produced by this Makefile.

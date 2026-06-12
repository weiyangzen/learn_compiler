# Research: sources/llvm-project/lldb/test/API/functionalities/ubsan/basic/Makefile

## Purpose
This Makefile declares how the LLDB API test fixture in this directory is built. It is harness metadata rather than executable test logic.

## Important APIs/Data Structures
- Build setting `C_SOURCES := main.c`.
- Build setting `CFLAGS_EXTRAS := -fsanitize=undefined -g -Wno-int-conversion -Wno-incompatible-pointer-types`.
- Custom target/rule `C_SOURCES`.
- Custom target/rule `CFLAGS_EXTRAS`.

## Control Flow
- Make evaluates local source/compiler/linker variables, then delegates common rules through `include Makefile.rules`.
- Custom object rules run before common linking for generated or preprocessed support objects.

## Dependencies
- Includes `Makefile.rules`.
- Depends on source files named in `C_SOURCES`, `CXX_SOURCES`, or `OBJCXX_SOURCES` when present.

## Integration Points
- Consumed by LLDB's test build system when Python tests in the same directory call `self.build()`.
- Variables such as `ENABLE_THREADS`, sanitizer flags, and linker extras shape the inferior program that the test runner debugs.

## Risks
- Incorrect source lists or flags can make the Python test fail before any debugger assertion runs.
- Platform-specific linker/compiler settings may not be portable across all LLDB builders.

## Test and Build Signals
- C_SOURCES := main.c
- CFLAGS_EXTRAS := -fsanitize=undefined -g -Wno-int-conversion -Wno-incompatible-pointer-types
- include Makefile.rules

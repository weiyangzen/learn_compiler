# Research: sources/llvm-project/lldb/test/API/functionalities/dead-strip/Makefile

## Purpose
This Makefile is the build harness for the LLDB API test directory `dead-strip`. It describes which debuggee source(s), language mode, framework flags, or shared test make rules are needed so the Python API test can launch a predictable inferior.
It has 20 lines and sits beside these listed files: `Makefile, TestDeadStrip.py, main.c`.

## Important APIs and Data Structures
- Build variables: `C_SOURCES := main.c`; `OS = $(shell uname -s)`; `LD_EXTRAS = -Xlinker -dead_strip`; `CFLAGS_EXTRAS += -fdata-sections -ffunction-sections`; `LD_EXTRAS = -Xlinker /OPT:REF`; `LD_EXTRAS = -Wl,--gc-sections`; `MAKE_DSYM := NO`
- Included make fragments: `include Makefile.rules`

## Control Flow
- The LLDB test harness evaluates the variables in this file, includes the shared test make rules, builds the named sources, then lets the Python test launch the resulting executable.

## Dependencies
- Uses `C_SOURCES := main.c`.
- Uses `OS = $(shell uname -s)`.
- Uses `LD_EXTRAS = -Xlinker -dead_strip`.
- Uses `CFLAGS_EXTRAS += -fdata-sections -ffunction-sections`.
- Uses `LD_EXTRAS = -Xlinker /OPT:REF`.
- Uses `LD_EXTRAS = -Wl,--gc-sections`.
- Uses `MAKE_DSYM := NO`.
- Includes shared harness fragment `include Makefile.rules`.

## Integration Points
- Consumed by the LLDB test-suite make harness from the same directory as the companion `Test*.py` file.

## Risks
- Incorrect source variables, language flags, or missing shared make includes will cause the companion API test to fail before debugger assertions run.

## Test and Build Signals
- Build signals are the make variables and shared include lines: `C_SOURCES := main.c`; `OS = $(shell uname -s)`; `LD_EXTRAS = -Xlinker -dead_strip`; `CFLAGS_EXTRAS += -fdata-sections -ffunction-sections`; `LD_EXTRAS = -Xlinker /OPT:REF`; `LD_EXTRAS = -Wl,--gc-sections`; `MAKE_DSYM := NO`; `include Makefile.rules`.

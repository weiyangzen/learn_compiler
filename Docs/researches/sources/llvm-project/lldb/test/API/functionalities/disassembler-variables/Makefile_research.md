# Research: sources/llvm-project/lldb/test/API/functionalities/disassembler-variables/Makefile

## Purpose
This Makefile is the build harness for the LLDB API test directory `disassembler-variables`. It describes which debuggee source(s), language mode, framework flags, or shared test make rules are needed so the Python API test can launch a predictable inferior.
It has 32 lines and sits beside these listed files: `Makefile, TestVariableAnnotationsDisassembler.py, d_original_example.s, live_across_call.s, loop_reg_rotate.s, regs_fp_params.s`.

## Important APIs and Data Structures
- Build variables: `ASM_SOURCES := \`; `ASM_OBJS := $(ASM_SOURCES:.s=.o)`; `C_SOURCES := dummy_main.c`
- Included make fragments: `include Makefile.rules`

## Control Flow
- The LLDB test harness evaluates the variables in this file, includes the shared test make rules, builds the named sources, then lets the Python test launch the resulting executable.

## Dependencies
- Uses `ASM_SOURCES := \`.
- Uses `ASM_OBJS := $(ASM_SOURCES:.s=.o)`.
- Uses `C_SOURCES := dummy_main.c`.
- Includes shared harness fragment `include Makefile.rules`.

## Integration Points
- Consumed by the LLDB test-suite make harness from the same directory as the companion `Test*.py` file.

## Risks
- Incorrect source variables, language flags, or missing shared make includes will cause the companion API test to fail before debugger assertions run.

## Test and Build Signals
- Build signals are the make variables and shared include lines: `ASM_SOURCES := \`; `ASM_OBJS := $(ASM_SOURCES:.s=.o)`; `C_SOURCES := dummy_main.c`; `include Makefile.rules`.

# Research: sources/llvm-project/flang-rt/examples/ExternalHelloWorld/external-hello.cpp

## Purpose

`external-hello.cpp` demonstrates direct use of the Flang runtime entry points from C++. It performs list-directed output, prompts for list-directed input, echoes the value, pauses, and ends the Fortran runtime program state.

## Important APIs/Data Structures

- `RTNAME(ProgramStart)`, `RTNAME(PauseStatement)`, and `RTNAME(ProgramEndStatement)` manage runtime program lifecycle.
- `IONAME(BeginExternalListOutput)`, `IONAME(BeginExternalListInput)`, and `IONAME(EndIoStatement)` create and close I/O statements.
- Output helpers include `OutputAscii`, `OutputInteger64`, `OutputReal64`, `OutputComplex64`, and `OutputLogical`; input uses `InputInteger`.

## Control Flow

`main()` starts the runtime, calls `output1()` to write representative values, calls `input1()` to prompt for and read an integer, pauses, ends the runtime program, and returns zero. Each I/O sequence begins a statement, transfers values, and ends the statement.

## Dependencies

It depends on `flang/Runtime/io-api.h`, `flang/Runtime/main.h`, `flang/Runtime/stop.h`, C string utilities, numeric limits, and the linked Flang runtime library.

## Integration Points

The example exercises the public C-compatible runtime entry names from non-Fortran code and is built by the `ExternalHelloWorld` CMake target. It is a practical smoke test for runtime initialization and external unit I/O.

## Risks

The program requires user input and calls pause, so it is unsuitable for default automated runs. It assumes default external input/output units are configured by `ProgramStart`.

## Test/Build Signals

A successful build confirms headers and runtime library linkage. Manual execution should print values, accept an integer, echo it after `Result:`, pause, and terminate through the runtime end statement.

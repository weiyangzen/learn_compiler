# Research: sources/llvm-project/compiler-rt/lib/orc/run_program_wrapper.cpp

## Purpose

`run_program_wrapper.cpp` adapts a platform-specific `__orc_rt_run_program` function to the ORC wrapper-function ABI. It lets a controller request execution of a JITed entry point with serialized string arguments.

## Important APIs and Data Structures

It declares `__orc_rt_run_program(const char *JITDylibName, const char *EntrySymbolName, int argc, char *argv[])` and exports `__orc_rt_run_program_wrapper`.

## Control Flow

The wrapper deserializes a JITDylib name, entry symbol name, and sequence of argument strings. It copies each string_view into null-terminated storage, builds an argv vector with a trailing null pointer, calls `__orc_rt_run_program`, serializes the returned `int64_t`, and releases the wrapper result.

## Dependencies

The file depends on `adt.h`, `common.h`, `wrapper_function_utils.h`, SPS string/sequence serialization, vector storage, unique pointers, and a platform alias or implementation of `__orc_rt_run_program`.

## Integration Points

COFF, ELFNix, and MachO platform files each implement a platform-specific run-program function that opens a JITDylib, looks up an entry point, calls it, and closes the handle. This wrapper provides the generic remote invocation surface.

## Risks

Argument strings are copied because incoming string_views are not null-terminated. `argc` is derived from the vector size and cast to `int`; extremely large argument lists would be problematic. The platform `__orc_rt_run_program` symbol must be correctly provided or aliased.

## Test and Build Signals

Build signals are successful linkage with a platform run-program function. Runtime signals include controller calls producing a valid argv array and receiving the JITed entry point's return code.

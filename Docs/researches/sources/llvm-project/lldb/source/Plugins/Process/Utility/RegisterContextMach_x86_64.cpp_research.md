# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterContextMach_x86_64.cpp

## Purpose
Implements the Apple Mach-backed x86_64 register access hooks for the Darwin x86_64 base class.

## Important APIs/data structures
Defines constructor/destructor and overrides `DoReadGPR`, `DoReadFPU`, `DoReadEXC`, `DoWriteGPR`, `DoWriteFPU`, and `DoWriteEXC` using Mach thread-state APIs.

## Control flow
Reads pass the thread ID, Darwin flavor, struct pointer, and word count to `thread_get_state`. Writes cast cached structs to `thread_state_t` and pass word counts to `thread_set_state`.

## Dependencies
Compiled only under `__APPLE__`; depends on `RegisterContextMach_x86_64.h`, `<mach/thread_act.h>`, and the Darwin x86_64 base class in the listed files.

## Integration points
Completes `RegisterContextDarwin_x86_64` by providing concrete OS access to live Mach thread state.

## Risks
Correctness depends on flavor IDs and word counts inherited from the base. The raw casts bypass type safety, so any struct layout mismatch can corrupt register state.

## Test/build signals
Build signals include Apple-only compilation and satisfaction of all pure virtual hooks. Runtime signals include LLDB register read/write and stepping on Darwin x86_64 threads.

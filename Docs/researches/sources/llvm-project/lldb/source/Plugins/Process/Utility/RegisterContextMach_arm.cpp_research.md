# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterContextMach_arm.cpp

## Purpose
Implements the Apple Mach-backed ARM register access hooks for the Darwin ARM base class.

## Important APIs/data structures
Defines `RegisterContextMach_arm` constructor/destructor and overrides `DoReadGPR`, `DoReadFPU`, `DoReadEXC`, `DoReadDBG`, `DoWriteGPR`, `DoWriteFPU`, `DoWriteEXC`, and `DoWriteDBG` using Mach `thread_get_state` and `thread_set_state`.

## Control flow
Each read creates a `mach_msg_type_number_t` count from the base-class word count and calls `thread_get_state` with the thread ID, flavor, and destination struct. Writes cast const cached structs to `thread_state_t` and call `thread_set_state` with the matching word count.

## Dependencies
Compiled only under `__APPLE__`; depends on `RegisterContextMach_arm.h`, Mach thread headers, and the Darwin ARM base class declared outside this listed file set.

## Integration points
Completes the Darwin ARM template-method implementation by binding LLDB register operations to Mach kernel thread-state APIs.

## Risks
Const casts and raw Mach pointers make struct layout and word-count correctness critical. Mach return codes are passed upward as integer errors and must be interpreted by the base class.

## Test/build signals
Build signals include Apple-only compilation and all abstract hooks satisfied. Runtime signals include successful register reads/writes, exception/debug state access, and hardware breakpoint state behavior on ARM Darwin targets.

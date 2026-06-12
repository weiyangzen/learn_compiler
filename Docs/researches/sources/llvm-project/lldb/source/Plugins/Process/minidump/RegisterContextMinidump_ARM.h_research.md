# Research: sources/llvm-project/lldb/source/Plugins/Process/minidump/RegisterContextMinidump_ARM.h

## Purpose
Declares the ARM minidump `RegisterContext` implementation and the raw ARM context layout used by Breakpad/Crashpad-style minidumps.

## Important APIs/data structures
- `RegisterContextMinidump_ARM : RegisterContext` exposes immutable register access and register metadata.
- `Context` stores `context_flags`, integer registers `r[16]`, `cpsr`, `fpscr`, and D/S/Q floating-point views.
- `Flags` identifies ARM integer and floating-point context groups.
- `QRegValue` models 128-bit Q registers as two 64-bit halves.

## Control flow
Constructed from a `DataExtractor` and an Apple-vendor flag. After construction, invalidation is a no-op and reads are served from the copied context bytes.

## Dependencies
Depends on `MinidumpTypes.h`, LLDB `RegisterContext`, register-info interfaces, LLVM ArrayRef and bitmask utilities.

## Integration points
Used only by `ThreadMinidump` for ARM target architecture. Static register-info helpers support unit tests that validate table completeness.

## Risks
The raw context struct layout is part of the on-disk ABI. Any mismatch breaks register decoding. The Apple FP distinction means callers must pass the correct vendor-derived flag.

## Test/build signals
Compilation through `lldbPluginProcessMinidump`; behavioral tests should instantiate the context over fixture bytes and assert register metadata/read values.

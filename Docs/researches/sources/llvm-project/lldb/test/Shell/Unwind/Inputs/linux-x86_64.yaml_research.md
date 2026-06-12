# Research: sources/llvm-project/lldb/test/Shell/Unwind/Inputs/linux-x86_64.yaml

## Purpose
Minidump YAML fixture for Linux x86_64 unwind/minidump tests.

## Important APIs/Data Structures
Defines ThreadList, Exception, and SystemInfo streams, including a thread context blob, stack bytes, exception code, and AMD64 Linux system metadata.

## Control Flow
A parent test materializes the minidump and asks LLDB to load the crash context, inspect the thread, and attempt stack/unwind behavior from the supplied context and stack.

## Dependencies
Depends on LLVM minidump YAML tooling and LLDB minidump support.

## Integration Points
Provides deterministic Linux AMD64 crash data for LLDB unwind and process-minidump tests.

## Risks
The binary context blob is opaque and position-sensitive. Editing it without updating expectations can make the dump invalid or change register state.

## Test/Build Signals
No local RUN lines; parent tests validate LLDB behavior after loading the generated minidump.

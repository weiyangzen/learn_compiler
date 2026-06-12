# Research: sources/llvm-project/lldb/include/lldb/Host/windows/AutoHandle.h

## Purpose
Defines an RAII wrapper for Windows `HANDLE` values.

## Important APIs and Data Structures
`AutoHandle` stores a handle and invalid sentinel, closes valid handles in the destructor, supports move-like ownership through `Reset`/release-style operations, and exposes `IsValid` and handle access.

## Control Flow
A caller constructs the wrapper with an owned handle; destruction closes it unless ownership has been released or reset. The invalid sentinel allows both `NULL` and `INVALID_HANDLE_VALUE` styles.

## Dependencies
Depends on LLDB's normalized `windows.h` wrapper for Windows handle declarations.

## Integration Points
Used throughout Windows host file, process, pipe, and console code to keep handle lifetime exception-safe.

## Risks
Using the wrong invalid sentinel or wrapping borrowed handles can close handles unexpectedly. Copying must remain disabled or carefully controlled.

## Test/Build Signals
Signals include Windows host builds and tests that create/close process, pipe, file, and console handles.

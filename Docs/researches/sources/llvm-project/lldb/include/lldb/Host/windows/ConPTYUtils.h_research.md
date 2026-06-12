# Research: sources/llvm-project/lldb/include/lldb/Host/windows/ConPTYUtils.h

## Purpose
Declares utility filtering for Windows ConPTY control sequences.

## Important APIs and Data Structures
`StripConPTYSequences(void *data, size_t &len, bool strip_init)` mutates an output buffer and length to remove ConPTY-specific escape/control sequences.

## Control Flow
Connection code reads bytes from a pseudo console, calls this helper before delivering data, and forwards the shortened buffer to LLDB consumers.

## Dependencies
Depends only on `<cstddef>` in the declaration; implementation handles terminal escape parsing.

## Integration Points
Integrated with `ConnectionConPTY` so command/process output looks like normal terminal data to higher layers.

## Risks
In-place filtering risks corrupting multibyte or partial escape sequences across read boundaries. Over-stripping can remove legitimate program output.

## Test/Build Signals
Signals include Windows ConPTY I/O tests and manual/API tests that launch console programs under LLDB.

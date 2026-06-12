# Research: sources/llvm-project/lldb/source/Host/common/ConPTYUtils.cpp

## Purpose

`ConPTYUtils.cpp` strips control sequences emitted by Windows ConPTY that LLDB does not want to expose to consumers. It mutates an output buffer in place and updates its visible length.

## Important APIs and Data Structures

- `lldb_private::StripConPTYSequences(void *data, size_t &len, bool strip_init)` is the only function in this file.
- The function recognizes cursor-position query, optional initialization SGR/cursor-show sequences, Win32 input mode toggles, focus-event toggles, and OSC window-title sequences.
- It uses a read pointer, write pointer, and end pointer over the caller-provided byte buffer.

## Control Flow

The function scans bytes from input to output. Ordinary bytes are copied forward. When it sees ESC, it compares the remaining buffer with known ConPTY sequences and advances the input pointer without copying for recognized sequences. If `strip_init` is true, it also removes initialization reset/show-cursor sequences. OSC title sequences consume through BEL if present, or through the end of the buffer if incomplete. Unrecognized ESC bytes are preserved.

## Dependencies

The file depends on `lldb/Host/windows/ConPTYUtils.h` and C `cstring` functions `memcmp()` and `memchr()`. It is listed among common host sources even though the included header lives under the Windows host namespace.

## Integration Points

Windows ConPTY connection and pseudo-console code can call this helper before delivering terminal output to LLDB layers or tests. By living in `lldbHost`, it is available with the rest of host terminal/process utilities.

## Risks

The function mutates the caller's buffer and assumes `len` accurately bounds valid data. Incomplete OSC title sequences are dropped to the end, which avoids leaking partial control data but can hide trailing bytes if the sequence was fragmented. Only explicitly recognized sequences are stripped; new ConPTY escape patterns will pass through until added.

## Test/Build Signals

Build signals include successful compilation of the common host source set with the Windows ConPTY header available. Runtime signals include unit tests or terminal integration tests where known ConPTY initialization, cursor query, focus reporting, Win32 input mode, and title sequences are removed while ordinary text and unknown escape sequences remain intact.

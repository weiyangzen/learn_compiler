# Research: sources/llvm-project/libc/src/stdio/printf_core/writer.h

## Purpose

`writer.h` defines printf-core output buffering and character-count tracking. It abstracts bounded string output, stream flushing, and dynamically resizing buffers behind a common `Writer` interface.

## Important APIs/data structures

Important APIs and structures are `WriteMode`, `Mode`, `WriteBuffer`, `DropOverflowBuffer`, `FlushingBuffer`, `ResizingBuffer`, `Writer<write_mode>`, `write(string_view)`, `write(char, size_t)`, `write(char)`, and `get_chars_written()`.

## Control flow

Normal writes append into the current buffer when space is available. On overflow, the buffer-specific hook either copies what fits and drops the rest, flushes current and new bytes to a stream writer, or calls a resize callback. The writer always increments `chars_written` by the attempted output length.

## Dependencies

Dependencies include string views, optimization/config macros, printf core structs, inline memory copy, inline memory set, and the write-mode definition file.

## Integration points

All printf converters and entrypoints write through this abstraction. Public wrappers choose the concrete buffer type according to destination: `snprintf`/`sprintf`, `vfprintf`, or `vasprintf`.

## Risks

Risks include overflow hook sign conventions, count-versus-storage differences for truncating output, buffer cursor consistency after failed flush/resize, and runtime-dispatch casts matching actual buffer objects.

## Test/build signals

Build signals are successful instantiation for all write modes. Test signals include truncation with correct return count, stream flush boundaries, large padding, resize growth, and error propagation from hooks.

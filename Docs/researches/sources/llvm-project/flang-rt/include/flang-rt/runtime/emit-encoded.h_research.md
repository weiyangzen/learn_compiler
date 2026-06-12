# Research: sources/llvm-project/flang-rt/include/flang-rt/runtime/emit-encoded.h

## Purpose

`emit-encoded.h` provides templates for emitting CHARACTER data while handling UTF-8 conversion, internal character-kind conversion, repeated characters, and stream-newline record advancement.

## Important APIs/Data Structures

- `EmitEncoded<CONTEXT, CHAR, NL_ADVANCES_RECORD>` emits character arrays through a context.
- `EmitAscii` uses a fast path for simple external formatted records.
- `EmitRepeated` emits one character repeatedly with fast and encoded paths.
- The `CONTEXT` contract includes `GetConnectionState`, `Emit`, and `AdvanceRecord`.

## Control Flow

For stream external output, newlines are split and converted into record advancements. If the connection uses UTF-8, characters are encoded into a small stack buffer and flushed to the context. Otherwise the code emits raw bytes when kinds match or converts each character to the internal I/O kind with endian-aware byte selection.

## Dependencies

It depends on connection state, execution environment endianness, runtime tools, UTF helpers, and context classes from I/O statement implementations.

## Integration Points

Format processing, list-directed output, and internal/external I/O use these helpers to centralize character encoding policy. `format-implementation.h` calls `EmitAscii` for literals and Hollerith fields.

## Risks

Byte-vs-character accounting is subtle for UTF-8 and internal kind 2/4 I/O. The stack buffer flush threshold must leave room for maximum UTF-8 expansion. Stream newline advancement only applies for external stream output.

## Test/Build Signals

Tests should cover ASCII fast paths, UTF-8 external output, wide-character internal output, endian-sensitive kind conversion, repeated output, and stream records split by newline.

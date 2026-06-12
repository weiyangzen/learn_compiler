# Research: sources/llvm-project/libcxx/test/support/stream_types.h

## Purpose
Provides custom stream buffers for input and output edge-case tests.

## Important APIs/Data Structures
`non_buffering_streambuf<CharT>` reads from an underlying string without exposing a get area. `failing_streambuf<CharT>` stores written characters until a configured failure point.

## Control Flow
`non_buffering_streambuf` overrides `underflow` to peek and `uflow` to consume. `failing_streambuf` overrides `overflow`, returning EOF once the stored character count reaches `fail_at_`.

## Dependencies
Uses `<streambuf>`, `<string>`, and `<utility>`.

## Integration Points
Iostream and formatting tests use these buffers to validate code paths that cannot assume buffered input or successful output.

## Risks
The buffers implement only the targeted virtual functions and are not full streambuf replacements. Failure timing is based on character count only.

## Test/Build Signals
Runtime stream state, stored output, and EOF behavior in consuming tests are the main signals.

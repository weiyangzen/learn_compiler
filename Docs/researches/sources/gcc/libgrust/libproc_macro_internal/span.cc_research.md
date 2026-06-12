# Research: sources/gcc/libgrust/libproc_macro_internal/span.cc

## Purpose
C++ implementation of the simple bridge span constructors used by the proc-macro runtime.

## Important APIs/Data Structures
Implements `Span::make_span` and `Span::make_unknown`.

## Control Flow
`make_span` stores explicit start and end offsets, while `make_unknown` returns a sentinel `{0, 0}` placeholder pending tighter GCC source-location integration.

## Dependencies
Depends on `span.h`.

## Integration Points
Integrates with every bridge token type that carries span information and with default constructors in other runtime files.

## Risks
Using `{0, 0}` as unknown is explicitly temporary and may collide with real locations if consumers ever interpret the numbers semantically without extra tagging.

## Test/Build Signals
Build signals are minimal and there are no tests.

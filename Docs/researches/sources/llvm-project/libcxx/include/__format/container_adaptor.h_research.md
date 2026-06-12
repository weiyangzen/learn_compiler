# Research: sources/llvm-project/libcxx/include/__format/container_adaptor.h

## Purpose

`container_adaptor.h` provides C++23 formatter specializations for standard container adaptors: `queue`, `priority_queue`, and `stack`. It formats the protected underlying container by using adaptor-provided libc++ access hooks.

## Important APIs and Data Structures

- `template<class _Adaptor, class _CharT> struct __formatter_container_adaptor`.
- `__maybe_const_container` chooses an appropriately const-qualified adaptor `container_type` for formatting.
- `formatter<ranges::ref_view<__maybe_const_container>, _CharT> __underlying_` delegates parsing and formatting to range formatting.
- Formatter specializations are provided for `queue<_Tp, _Container>`, `priority_queue<_Tp, _Container, _Compare>`, and `stack<_Tp, _Container>`.

## Control Flow

Parsing simply forwards to the underlying range formatter. Formatting obtains the adaptor's underlying container through `__get_container()`, wraps it as a reference-view-compatible target, and delegates output to the range formatter. The adaptor itself is not popped or copied element-by-element by this header.

## Dependencies

The header depends on format concepts, the primary `formatter`, range default formatting support, forward declarations for queue and stack adaptors, `ranges::ref_view`, const-detection helpers, and C++23 gating.

## Integration Points

This header connects `<format>` with `<queue>` and `<stack>` adaptor internals. It intentionally lives on the formatting side so adaptor headers do not need to include the heavier formatting machinery. The implementation depends on libc++ adaptor access to `__get_container()`.

## Risks

The formatter exposes the order of the underlying container as range formatting sees it; this must match standard expectations for adaptor formatting. Const selection must avoid trying to format mutable-only containers through const adaptors. The priority queue's underlying heap order is formatted as stored, not by repeatedly popping priority order.

## Test/Build Signals

Signals include C++23 formatter availability for `queue`, `stack`, and `priority_queue`, parse option forwarding to range formatters, formatting const and non-const adaptors, constraints based on the underlying container being formattable, and no added formatting dependencies in adaptor-only headers.

# Research: sources/gcc/libstdc++-v3/include/bits/ostream.h

## Purpose
This header defines `std::basic_ostream` and the bulk of libstdc++'s formatted output interface for `<ostream>`. It is the core abstraction that turns locale-aware formatting requests and raw buffer writes into stream output, while coordinating stream state, sentry-based pre/post actions, manipulators, and rvalue insertion support.

## Important APIs/Data Structures
- `basic_ostream<_CharT, _Traits>` is the main class template, derived virtually from `basic_ios`. It publishes standard stream typedefs, exposes constructors/destructor, and provides all output-facing member operations.
- Member inserters `operator<<` cover manipulators, integral types, floating-point types, pointers, stream buffers, and `nullptr_t`. Most arithmetic overloads forward into `_M_insert`.
- Unformatted output members `put`, `write`, and `flush`, plus positioning members `tellp`, `seekp(pos_type)`, and `seekp(off_type, seekdir)`, connect the formatting layer to the underlying `basic_streambuf`.
- `basic_ostream::sentry` is the guard object constructed at the start of formatted output operations. It checks stream health, flushes tied streams, and on destruction handles `unitbuf` flushing while suppressing exception leaks.
- Free `operator<<` overloads cover character insertion, string insertion, deleted overloads for incompatible character types in modern modes, and a generic rvalue-stream forwarding overload.

## Control Flow
- Most formatted inserters start by constructing `sentry`. If the guard evaluates true, the inserter performs formatting or buffer emission and updates stream state on failure.
- Arithmetic overloads primarily dispatch to `_M_insert`, which is the internal formatting funnel for locale-sensitive numeric and pointer output. Narrower arithmetic types are widened or cast to supported canonical types first.
- Character and string inserters use `__ostream_insert` from `bits/ostream_insert.h` when width/padding behavior is needed; otherwise they call `put` directly for the fast path.
- `sentry` constructor performs prefix work, especially flushing any tied stream before output begins. Its destructor performs suffix work for `unitbuf`, calling `pubsync()` directly on the stream buffer to avoid recursively constructing another sentry.
- Move construction and `swap` delegate to `basic_ios` state transfer, allowing stream objects to move while keeping the stream buffer and formatting state coherent.
- The rvalue `operator<<` simply forwards to lvalue insertion and then returns `std::move(__os)`, enabling chained insertion on temporary streams.

## Dependencies
- `<ios>` provides the `basic_ios`, `ios_base`, `basic_streambuf`, locale facets, and error-state machinery that `basic_ostream` builds on.
- `<bits/ostream_insert.h>` supplies the reusable width/padding insertion helper used by character and string overloads.
- `<bits/version.h>` is included with `__glibcxx_want_print` to expose feature-test-controlled print-related declarations such as syncbuf integration.
- The implementation relies on locale facets like `num_put` and `ctype`, and on standard exception/state management inherited from the iostream stack.

## Integration Points
- `basic_ostream` is the sink for `std::cout`, file streams, string streams, and all other ostream-derived types.
- Free inserter overloads in this header cooperate with helpers in `ostream_insert.h` and inline print helpers in `ostream_print.h`.
- `basic_streambuf` implementations are the actual byte/character transport. `basic_ostream` delegates `sputc`, `sputn`, `pubsync`, and seek/tell operations through the active buffer.
- Manipulators such as `std::endl`, `std::hex`, and custom function manipulators enter through the three manipulator overloads at the top of the class.

## Risks
- Correct behavior depends on sentry discipline. Any new inserter that bypasses sentry construction can skip tie flushing, width reset, or `unitbuf` semantics.
- Error propagation is subtle: formatted output is expected to set stream state bits and sometimes rethrow forced-unwind exceptions while swallowing ordinary exceptions. Diverging from that pattern can break iostream guarantees.
- Deleted overloads for character and string types intentionally block accidental numeric/pointer formatting in C++20-and-later modes. Changes here can silently alter overload resolution.
- Positioning and buffer synchronization depend on streambuf implementations. Misbehaving custom buffers can surface as badbit/failbit transitions in ostream code.

## Test/Build Signals
- The file requires hosted iostream support via `bits/requires_hosted.h`, so freestanding builds should exclude it.
- Wide coverage is implied by the number of standard overload families here: numeric formatting, pointer formatting, manipulators, string insertion, streambuf insertion, rvalue insertion, and unitbuf/tied-stream behavior all need regression coverage.
- Conditional overloads for `_Float16`, `_Float32`, `_Float64`, `_Float128`, `char8_t`, and `wchar_t` signal that build behavior varies with target floating-point and character-type support macros.

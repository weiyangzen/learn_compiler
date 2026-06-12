# Research: sources/llvm-project/libcxx/src/iostream.cpp

## Purpose

`iostream.cpp` defines and initializes the standard stream objects such as `cin`, `cout`, `cerr`, `clog`, and their optional wide-character counterparts. It uses carefully separated storage for ABI-stable public stream objects and private stream buffer state.

## Important APIs and Data Structures

- `union stream<StreamT>` stores the public stream object without automatic construction or destruction.
- `union stream_data<StreamT, BufferT>` stores the private buffer and `mbstate_t`.
- `init_stream(FILE*, stream<StreamT>&, stream_data<StreamT, BufferT>&)` constructs a buffer around a C `FILE*` and then constructs the stream around that buffer.
- The `STREAM` macro defines exported stream storage and private data, with Microsoft ABI assembly names when needed.
- `DoIOSInit` constructs and flushes standard streams.
- `ios_base::Init` ensures one-time standard stream initialization.

## Control Flow

At static initialization, `__start_std_streams` from `iostream_init.h` triggers `ios_base::Init`, whose constructor initializes a function-local static `DoIOSInit`. `DoIOSInit` optionally forces Windows locale TLS initialization, constructs stdin/stdout/stderr stream buffers and stream objects, ties input and error streams to output streams, and enables `unitbuf` for `cerr` and `wcerr`. Its destructor flushes output and log streams during termination.

## Dependencies

The file includes `std_stream.h`, `<__memory/construct_at.h>`, `<__ostream/basic_ostream.h>`, and `<istream>`. It uses C `FILE*` objects `stdin`, `stdout`, and `stderr`, libc++ stdin/stdout buffer types, ABI namespace macros, optional wide-character support, and Windows locale APIs under `_LIBCPP_MSVCRT_LIKE`.

## Integration Points

This translation unit backs the declarations in `<iostream>` while intentionally avoiding including that header because the internal storage types differ from the declared public stream types. It integrates C stdio handles, libc++ stream buffers, standard stream globals, stream tying, `ios_base::Init`, and platform-specific ABI symbol naming.

## Risks

The file deliberately relies on fragile ODR assumptions: public stream objects must keep the expected size and symbol identity even though this TU uses union wrappers. Initialization order is critical, especially for Windows locale TLS and for reserved init priorities. Changing stream storage layout or including `<iostream>` here can break ABI or initialization.

## Test and Build Signals

Build signals include successful libc++ library builds for Itanium and Microsoft ABIs, with and without wide characters. Runtime signals include usable standard streams before `main`, correct ties and `unitbuf` behavior, flushed output at program exit, no locale TLS teardown crashes on Windows-like targets, and ABI symbol checks for `cin`, `cout`, `cerr`, and related globals.

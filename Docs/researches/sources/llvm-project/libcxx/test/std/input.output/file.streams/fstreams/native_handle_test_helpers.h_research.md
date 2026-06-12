# Research: sources/llvm-project/libcxx/test/std/input.output/file.streams/fstreams/native_handle_test_helpers.h

## Purpose
This helper header centralizes positive C++26 native file-handle validation for file streams and file buffers.

## Important APIs/data structures
`is_handle_valid`, `test_native_handle`, and `test_native_handle_type` validate native handle type identity, trivial-copyable/semiregular properties, and live handle validity.

## Control flow
The helper opens a temporary file, obtains non-const and const native handles, checks they match `rdbuf()->native_handle()`, closes the stream, and verifies the stale handle is no longer valid.

## Dependencies
This helper depends on `<cassert>`, `<cerrno>`, `<concepts>`, `<cstdio>`, `<fstream>`, `<filesystem>`, `<type_traits>`, `<utility>`, `<io.h>`, `<windows.h>`. Lit/build annotations are No explicit lit directive was found in the file body..

## Integration points
It is included by multiple listed fstream tests to avoid duplicating platform-specific buffer and native-handle checks.

## Risks
Platform divergence is the main risk: Windows `HANDLE` and POSIX file descriptors have different validity checks, while wide-character and C++26 gates must match the callers.

## Test/build signals
Expected signals are successful template instantiation by including tests and assertions such as `noexcept(f.native_handle()));`; `noexcept(std::as_const(f).native_handle()));`; `std::is_trivially_copyable_v<typename StreamT::native_handle_type>);`; `std::semiregular<typename StreamT::native_handle_type>);`; `std::is_same_v<typename StreamT::native_handle_type`; `is_handle_valid(handle)`.

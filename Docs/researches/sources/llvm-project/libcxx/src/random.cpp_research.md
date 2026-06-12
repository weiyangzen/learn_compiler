# Research: sources/llvm-project/libcxx/src/random.cpp

## Purpose
This file implements `std::random_device` for the platform entropy backend selected at build time. It bridges the C++ API to `getentropy`, `arc4random`, `/dev/random`-style file descriptors, Windows `rand_s`, or Fuchsia CPRNG.

## Important APIs/data structures
The public definitions are `random_device::random_device(const string&)`, `~random_device()`, `operator()()`, and `entropy()`. For `/dev/random` backends, the object stores an open file descriptor `__f_`. Other backends are stateless after construction.

## Control flow
Backend selection is entirely preprocessor-driven. `getentropy`, Windows, and Fuchsia constructors accept only the token `"/dev/urandom"` and throw `system_error` for unsupported tokens. The `/dev/random` backend opens the requested token path, reads until a full `unsigned` is produced, retries on `EINTR`, and throws on EOF or other read errors. `arc4random` simply returns its result. `entropy()` reports Linux `RNDGETENTCNT` when available for file descriptors, full result width for arc4random/Fuchsia, and zero for unknown entropy estimates.

## Dependencies
The file depends on `<random>`, `<string>`, `<limits>`, system-error throwing helpers, errno/stdio/stdlib, and backend-specific headers such as `<sys/random.h>`, `<fcntl.h>`, `<unistd.h>`, Linux random ioctl headers, or Zircon syscalls.

## Integration points
`std::random_device` is commonly used to seed pseudo-random engines and for direct nondeterministic values. `random_shuffle.cpp` uses a different internal generator, but user-facing random functionality in `<random>` depends on this entropy source.

## Risks
Entropy APIs differ in blocking behavior, failure modes, token support, and entropy reporting. The `/dev/random` path must handle partial reads and EINTR correctly. Hard-coding token acceptance for some backends may surprise users passing other implementation-specific tokens. Backend macros must ensure exactly one implementation is selected.

## Test/build signals
Signals include backend-specific builds, construction with supported and unsupported tokens, failure injection for open/read/getentropy/rand_s, entropy value tests where deterministic, and runtime smoke tests that `operator()()` returns without truncation or unhandled EINTR.

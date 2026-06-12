# Research: sources/gcc/libgo/misc/cgo/testtls/tls_unix.c

## Purpose
This file tests thread-local storage behavior in C code called from or alongside Go.

## Important APIs/Data Structures
The central data item is the `static __thread int tls` variable, accessed through the functions `setTLS` and `getTLS`.

## Control Flow
Each function is a one-liner: `setTLS` stores a value into TLS and `getTLS` returns it. The interesting property is per-thread storage separation, not control flow.

## Dependencies
It depends on compiler and platform support for `__thread` TLS on Unix-like targets.

## Integration Points
This file is part of cgo TLS tests, where Go code verifies that C TLS state behaves correctly across thread switches and callbacks.

## Risks
TLS support varies across platforms and loaders, which is why similar code is often excluded on some systems elsewhere in the tree. Misconfigured TLS shows up as cross-thread value bleed or unresolved symbols.

## Test/Build Signals
Successful compilation and downstream use are the main validation signals.

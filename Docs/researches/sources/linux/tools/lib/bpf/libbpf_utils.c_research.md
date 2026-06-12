# Research: sources/linux/tools/lib/bpf/libbpf_utils.c

## Purpose
`libbpf_utils.c` implements general utility functions shared by libbpf: human-readable error conversion and a compact SHA-256 implementation used internally.

## Important APIs/Data Structures
- `libbpf_strerror_table` maps libbpf-private error numbers to messages.
- `libbpf_strerror` writes a POSIX or libbpf-specific error string into a user buffer and returns libbpf-style error codes.
- `libbpf_errstr` returns a short symbolic string for common negative errno values, using thread-local fallback storage for unknown values.
- `get_unaligned_be32` and `put_unaligned_be32` read/write big-endian 32-bit words through `memcpy`.
- SHA-256 helpers include constants `sha256_K`, boolean/rotation macros, `sha256_blocks`, and public internal function `libbpf_sha256`.

## Control Flow
`libbpf_strerror` normalizes positive and negative errors, dispatches ordinary errno values through `strerror_r`, dispatches libbpf-private errors through the table, and reports unknown libbpf errors with a generated string. `libbpf_errstr` switches over common negative errno values and formats unknown numbers in a small thread-local buffer. `libbpf_sha256` initializes the SHA-256 state, processes whole 64-byte blocks, pads the final one or two blocks with length metadata, processes final blocks, and writes the digest in big-endian order.

## Dependencies
The file includes standard string/error/stdio/inttypes headers, `<linux/kernel.h>` for helpers such as `roundup`, public `libbpf.h`, and `libbpf_internal.h` for error wrappers, endian helpers, `ror32`, and digest constants. It deliberately poisons kernel-only integer typedefs.

## Integration Points
`libbpf_strerror` is public through `libbpf.h`. `libbpf_errstr` and `libbpf_sha256` are declared in `libbpf_internal.h` and used by internal logging, diagnostics, and hashing paths. Error helpers are referenced from probing, netlink, linker, and other implementation files when producing warnings or returning normalized errors.

## Risks
`libbpf_strerror_table` must remain aligned with enum values in `libbpf.h`; gaps or renamed errors could produce NULL messages or misleading diagnostics. The `libbpf_errstr` fallback buffer is thread-local but overwritten on each call in the same thread. The SHA-256 code is hand-rolled, so endian, padding, and length-overflow behavior need regression coverage. Pointer arithmetic on `void *` relies on compiler extensions accepted by the project toolchain.

## Test/Build Signals
Build signals include successful compilation with poisoned kernel typedefs and availability of endian conversion macros. Unit signals should include known-answer SHA-256 test vectors, error-string tests for POSIX errno values, libbpf-private error values, unknown values, truncation returning `-ERANGE`, invalid buffer returning `-EINVAL`, and thread-local `libbpf_errstr` behavior.

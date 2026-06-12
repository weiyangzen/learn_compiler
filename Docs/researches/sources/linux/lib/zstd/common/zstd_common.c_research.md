# Research: sources/linux/lib/zstd/common/zstd_common.c

## Purpose
`zstd_common.c` provides small exported/common zstd utility symbols for version reporting and error decoding. It bridges public zstd API calls to constants from the public kernel zstd header and error helpers from the internal zstd error module.

## Important APIs/Data Structures
- `ZSTD_versionNumber()` returns `ZSTD_VERSION_NUMBER`.
- `ZSTD_versionString()` returns `ZSTD_VERSION_STRING`.
- `ZSTD_isError()` exposes `ERR_isError()` as a callable symbol after undefining the inline macro from `zstd_internal.h`.
- `ZSTD_getErrorName()` maps a function result code to an error-name string.
- `ZSTD_getErrorCode()` converts a `size_t` result into `ZSTD_ErrorCode`.
- `ZSTD_getErrorString()` maps a `ZSTD_ErrorCode` enum to a string.

## Control Flow
All functions are direct wrappers. The only notable compile-time control is `#define ZSTD_DEPS_NEED_MALLOC` before including internal headers, which selects the kernel dependency stubs for allocation symbols.

## Dependencies
- `error_private.h` provides `ERR_isError()`, `ERR_getErrorName()`, `ERR_getErrorCode()`, and `ERR_getErrorString()`.
- `zstd_internal.h` provides zstd public constants, internal macro aliases, and shared types.
- `zstd_deps.h` allocation stubs are enabled by `ZSTD_DEPS_NEED_MALLOC`.

## Integration Points
- External kernel users of the zstd API can call these symbols for version and error handling.
- Compression and decompression implementations return `size_t` values that these wrappers can classify.
- The file centralizes non-inline `ZSTD_isError()` so callers that need a symbol instead of a macro have one.

## Risks
- Error wrapper semantics must stay synchronized with `error_private.h`; changing encoding of error codes would affect all wrappers.
- Allocation stubs in the kernel port always fail, so any future code included through this path must not assume libc malloc availability.
- Undefining `ZSTD_isError` is intentional; removing it would risk compiling a macro instead of the exported function body.

## Test/Build Signals
- Link success confirms the public symbols are present once.
- Unit tests or callers can verify that known error results are classified and named consistently.
- Version-string checks validate synchronization with `<linux/zstd.h>`.

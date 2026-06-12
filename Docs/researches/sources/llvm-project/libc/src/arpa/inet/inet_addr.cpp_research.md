# Research: sources/llvm-project/libc/src/arpa/inet/inet_addr.cpp

## Purpose
Implements the legacy `inet_addr` API by delegating dotted IPv4 parsing to `inet_aton`.

## Important APIs/Data Structures
- Exported functions: `in_addr_t inet_addr(const char *cp)`.
- Types/enums/classes: `in_addr`.
- `inet_addr(const char *)` returns `in_addr_t` and uses a local `struct in_addr` result buffer.

## Control Flow
The function calls `inet_aton`; successful parses return the parsed `s_addr`, while failures return `INADDR_NONE`.

## Dependencies
- Includes: `src/arpa/inet/inet_addr.h`, `hdr/netinet_in_macros.h`, `hdr/types/in_addr_t.h`, `hdr/types/struct_in_addr.h`, `src/__support/common.h`, `src/arpa/inet/inet_aton.h`.
- Notable helper references: `LIBC_NAMESPACE_DECL`, `LLVM_LIBC_FUNCTION`.

## Integration Points
This is layered over `inet_aton` and is registered by the `arpa/inet` CMake manifest.

## Risks
- Main risks are ABI/signature drift from public headers, missing build dependencies, and thin wrappers silently diverging from the support routine semantics they delegate to.

## Test/Build Signals
- Build signal is successful compilation of the entrypoint object registered by the nearby CMake manifest.
- Runtime signal should come from libc unit tests or integration tests for the corresponding public API, especially boundary/error cases noted above.

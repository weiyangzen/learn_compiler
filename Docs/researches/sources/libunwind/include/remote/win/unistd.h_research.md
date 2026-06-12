# Research: sources/libunwind/include/remote/win/unistd.h

## Purpose
Supplies a minimal `unistd.h` compatibility interface for Windows cross-compilation, specifically constrained to `UNW_REMOTE_ONLY` libunwind builds.

## Important APIs/Data Structures
- Hard compile-time guard rejects non-`UNW_REMOTE_ONLY` use.
- Function declarations: `close`, `getpagesize`, `open`, `read`, `write`, `sysconf`.
- Macro `_SC_PAGESIZE` supplies the `sysconf` selector used by page-size queries.

## Control Flow
Compile-time control flow enforces the remote-only contract by triggering `#error` unless `UNW_REMOTE_ONLY` is defined.

## Dependencies
- `_MSC_VER` only.
- Includes `<stddef.h>`, `<stdint.h>`, `<stdio.h>`, and the compatibility `<sys/types.h>`.

## Integration Points
- Remote address-space and ELF-image code can use familiar POSIX file-descriptor APIs in Windows-targeted builds.
- The remote-only restriction aligns with the fact that local unwinding would need richer Unix process and signal semantics than this shim provides.

## Risks
- The guard is intentional because the shim is not complete enough for local unwinding.
- Successful compilation still depends on compatible runtime definitions for the declared POSIX-like functions.
- `_SC_PAGESIZE` is hard-coded and may not match wider POSIX numbering expectations.

## Test/Build Signals
- Build signal: remote-only Windows builds compile; non-remote builds fail fast.
- Runtime signal: descriptor I/O, page-size lookup, and file open/close operations behave consistently enough for remote ELF access code.

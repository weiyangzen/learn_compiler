# Research: sources/linux/scripts/ssl-common.h

## Purpose
`ssl-common.h` provides OpenSSL error-draining and fatal-error helper logic shared by signing/certificate tools.

## Important APIs/Data Structures
`drain_openssl_errors(int l, int silent)` consumes the OpenSSL error queue and optionally prints errors with the caller line number. The `ERR(cond, fmt, ...)` macro drains errors, evaluates a condition, and calls `errx(1, ...)` on failure.

## Control Flow
Callers invoke `ERR()` after OpenSSL operations. The macro drains any pending SSL errors before deciding whether to abort, ensuring diagnostics are not left queued.

## Dependencies
It depends on OpenSSL error APIs such as `ERR_peek_error()`, `ERR_peek_error_line()`, `ERR_error_string()`, and `ERR_get_error()`, plus `<err.h>`/`errx()` from includers.

## Integration Points
`sign-file.c` includes this header; related certificate extraction tools in the same scripts family can share it too.

## Risks
The diagnostic prefix says `main.c` regardless of including file, which can be confusing. The macro evaluates `cond` once into a boolean, which is good, but it exits the process and is unsuitable for recoverable errors.

## Test/Build Signals
Build success requires OpenSSL headers. Runtime failure paths should print drained SSL diagnostics before the fatal message.

# Research: sources/linux/net/dns_resolver/internal.h

## Purpose
This header defines private DNS Resolver shared declarations used by `dns_key.c` and `dns_query.c`.

## Important APIs and Data Structures
The payload slot enum defines `dns_key_data` and `dns_key_error`, used as indices into `key_preparsed_payload.payload.data` and `key.payload.data`. It declares `extern const struct cred *dns_resolver_cache` and `extern unsigned int dns_resolver_debug`.

Debug macros `kdebug`, `kenter`, and `kleave` emit conditional kernel debug messages tagged with the current task command when `dns_resolver_debug` is nonzero.

## Control Flow
There is no runtime control flow beyond macro expansion. Call sites use the enum to store either normal data or an encoded DNS error and use the macros for optional tracing.

## Dependencies
The header depends on core kernel, compiler, and scheduler headers for `unlikely`, `printk`, and `current->comm`.

## Integration Points
`dns_key.c` owns the extern definitions and key payload interpretation. `dns_query.c` relies on `dns_resolver_cache` to make secure request-key calls.

## Risks
The payload indices are an internal ABI between the resolver files; changing their order without updating all users would corrupt error/data interpretation. Debug output is controlled by a writable module parameter and may expose query names in logs when enabled.

## Test and Build Signals
Build signals are successful compilation of both resolver source files with consistent extern declarations. Runtime signals are optional debug messages when the module parameter is enabled.

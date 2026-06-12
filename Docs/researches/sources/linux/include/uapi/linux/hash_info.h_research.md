# Research: sources/linux/include/uapi/linux/hash_info.h

## Purpose
This header defines numeric identifiers for hash algorithms exposed in Linux UAPI contexts. It provides a compact enum that user space and kernel code can use when referring to digest algorithms without string names.

## Important APIs and Data Structures
`enum hash_algo` lists algorithms such as MD4, MD5, SHA-1, RIPEMD-160, SHA-2 variants, SHA-3 variants, SM3, Streebog variants, and a maximum marker.

## Control Flow
There is no executable code. A producer stores or transmits a `hash_algo` value, and the consumer maps the enum value to an implementation, digest length, or policy decision in its own context.

## Dependencies
The header is self-contained and does not include other headers.

## Integration Points
The enum can be shared by integrity, key, signature, filesystem, or crypto-facing ABIs that need stable hash identifiers.

## Risks
Numeric values are ABI-sensitive. Consumers must handle unknown or unsupported algorithms rather than assuming all enum values are implemented by the running kernel or local crypto library.

## Test and Build Signals
Build signals are UAPI include and switch coverage over `enum hash_algo`. Runtime signals depend on callers: correct algorithm selection, rejection of unsupported IDs, and compatibility when newer enum values appear.

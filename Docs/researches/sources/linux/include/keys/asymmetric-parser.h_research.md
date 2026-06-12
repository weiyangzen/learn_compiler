# Research: sources/linux/include/keys/asymmetric-parser.h

## Purpose
Declares the asymmetric key parser interface used to turn encoded key payloads into `public_key` and signature objects.

## Important APIs/data structures
The public surface includes structures/forward declarations `key_preparsed_payload`, `asymmetric_key_parser`, `list_head`, `module`; functions `register_asymmetric_key_parser`, `unregister_asymmetric_key_parser`. These declarations are consumed by key-type implementations and security/integrity code.

## Control flow
The header itself has no executable flow. The expected flow is key preparse or lookup, payload allocation/association with `struct key`, optional restriction or verification checks, and cleanup through the declared type-specific helpers.

## Dependencies
Depends on key-management core types supplied by includers; this header keeps implementation dependencies outside the declaration boundary.

## Integration points
Integrated with the kernel key retention service through exported `key_type` objects, keyring restrictions, authentication helpers, trusted-key backend operation tables, or asymmetric/signature verification paths.

## Risks
These declarations sit on security-sensitive boundaries. Incorrect payload lifetime handling, mismatched parser ownership, stale restriction logic, or backend operation-table mismatches can cause use-after-free bugs or trust decisions that do not match policy.

## Test/build signals
Build signals include matching prototypes with key-type implementation files and no missing forward declarations. Runtime signals include successful key add/search/request operations, expected permission failures, valid signature or blacklist decisions, and backend-specific trusted-key seal/unseal success.

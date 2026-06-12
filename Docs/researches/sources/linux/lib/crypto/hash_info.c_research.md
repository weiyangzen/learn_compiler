# Research: sources/linux/lib/crypto/hash_info.c

## Purpose

`hash_info.c` maps kernel hash algorithm identifiers to human-readable names and digest sizes.

## Important APIs and Data Structures

- `hash_algo_name[HASH_ALGO__LAST]` stores string names indexed by `enum hash_algo`.
- `hash_digest_size[HASH_ALGO__LAST]` stores digest byte lengths for the same identifiers.
- Both arrays are exported with `EXPORT_SYMBOL_GPL`.

## Control Flow

There is no active control flow. Consumers index the arrays with a valid hash algorithm enum to obtain a name or digest size.

## Dependencies

The file depends on `<crypto/hash_info.h>` for enum ordering and array declarations, `<linux/export.h>` for symbol export, and the broader kernel definitions of supported hash algorithms.

## Integration Points

The arrays are used by signature, integrity, key, and crypto code that needs stable mapping from hash IDs to names or sizes. The table must remain synchronized with the enum definition in the header.

## Risks

Incorrect ordering or missing entries can cause callers to use the wrong digest length or report the wrong algorithm name. The arrays assume callers validate enum bounds before indexing. Adding a new hash enum requires updating both arrays consistently.

## Test and Build Signals

Build signals include no designated-initializer mismatches with `HASH_ALGO__LAST`. Runtime signals include signature and integrity code resolving expected names/sizes, and tests that iterate all hash IDs detecting nonzero sizes for supported algorithms.

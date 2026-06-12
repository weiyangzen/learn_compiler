# Research: sources/gperf/lib/hash.h

## Purpose
`hash.h` is the public header for the small support-library hash function used by gperf internals. It exists to keep consumers decoupled from the implementation file while exposing a stable prototype.

## Important APIs/Data Structures
The entire API surface is `extern unsigned int hashpjw(const unsigned char *string, unsigned int len);`.
There are no structs or classes; the file’s role is declaration-only.

## Control Flow
The header has no runtime control flow. Its only compile-time control is the `_hash_h` include guard.

## Dependencies
The file has no includes of its own and depends only on the compiler understanding C++ linkage for the declared symbol.

## Integration Points
`sources/gperf/lib/hash.cc` provides the implementation.
`sources/gperf/src/hash-table.cc` includes `<hash.h>` and treats `hashpjw` as the hashing primitive for duplicate-key detection.

## Risks
The minimalist interface means callers have no type safety beyond raw byte pointer and length pairing; passing mismatched buffers or lengths is entirely a caller responsibility.
Any signature change would require coordinated updates in the library archive and all call sites.

## Test/Build Signals
Successful compilation of both `hash.cc` and `src/hash-table.cc` against this declaration is the immediate build signal.
Because the header is tiny, most behavioral validation happens at the integration level through the consumers that depend on `hashpjw`.

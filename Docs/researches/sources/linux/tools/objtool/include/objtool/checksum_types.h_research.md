# Research: sources/linux/tools/objtool/include/objtool/checksum_types.h

## Purpose
Defines the binary and in-memory checksum structures shared by objtool livepatch checksum generation and later diff processing.

## Important APIs/Data Structures
- `struct sym_checksum` stores an address and 64-bit checksum as data emitted for symbols.
- `struct checksum` contains an `XXH3_state_t *` and final `XXH64_hash_t` when `BUILD_KLP` is enabled.
- In non-livepatch builds, `struct checksum` is an empty type to keep symbol layout declarations buildable without xxhash state.

## Control Flow
This header only defines types. Livepatch builds allocate/update/finalize the state through `checksum.h`; diff code reads serialized `struct sym_checksum` entries from `.discard.sym_checksum`.

## Dependencies
Uses Linux integer typedefs such as `u64`. The livepatch branch includes `<xxhash.h>`.

## Integration Points
Embedded in `struct symbol` via `struct checksum csum` in `elf.h`. The serialized `struct sym_checksum` contract is read by `klp-diff.c` and must match the compiler/objtool output section layout.

## Risks
Any size/layout change to `struct sym_checksum` can break `klp-diff`'s section-size validation and compatibility with generated object files. Empty `struct checksum` behavior relies on compiler support for empty structs in this codebase context.

## Test/Build Signals
Livepatch-enabled builds should expose xxhash symbols and produce readable `.discard.sym_checksum` entries. `klp-diff` reports `struct sym_checksum size mismatch` when the serialized contract is broken.

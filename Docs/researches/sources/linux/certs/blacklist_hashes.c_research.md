# Research: sources/linux/certs/blacklist_hashes.c

## Purpose
Turns a generated include file into the compiled-in `blacklist_hashes[]` array consumed by the blacklist keyring.

## Important APIs/Data Structures
- `const char __initconst *const blacklist_hashes[]`.
- `#include "blacklist_hash_list"`: generated list of string literals plus terminating `NULL`.

## Control Flow
No runtime logic beyond static array initialization. The generated include file is injected directly into the initializer so the build can materialize hash entries from configuration input.

## Dependencies
- `blacklist.h`.
- Generated file `blacklist_hash_list` produced by `certs/Makefile`.

## Integration Points
- Supplies the static hashes that `blacklist_init()` loads into the `.blacklist` keyring.
- Sits at the boundary between build-time validation/generation and runtime security policy.

## Risks
- Entire correctness depends on the generated include file format; malformed generation would become a compile failure or, worse, a bad array layout if not caught.

## Test/Build Signals
- Strong build-time signal because missing or malformed generated input breaks compilation.
- Runtime success is indirectly visible when `blacklist_init()` iterates expected hashes.

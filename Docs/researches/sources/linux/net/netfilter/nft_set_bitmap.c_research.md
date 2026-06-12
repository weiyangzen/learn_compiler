# Research: sources/linux/net/netfilter/nft_set_bitmap.c

## Purpose
`nft_set_bitmap.c` implements a compact nftables set backend for small integer keys. It uses a two-bit generation-aware bitmap for fast membership tests and a list of full element extensions for control-plane walking and destruction.

## Important APIs/Data Structures
`struct nft_bitmap` contains an element list, bitmap size, and flexible bitmap bytes. `struct nft_bitmap_elem` embeds `struct nft_elem_priv`, a list node, and `struct nft_set_ext`. The backend exposes `nft_set_bitmap_type` with lookup, insert, remove, deactivate, flush, activate, walk, get, init, destroy, and estimate operations.

## Control Flow
Lookup maps an 8-bit or 16-bit key to a two-bit bitmap position and checks the current generation mask. Insert rejects an already-active element, sets the next-generation bit to enter pending-active state, and appends the element to the list. Activate sets both generation bits and clears transaction state. Deactivate/flush clear the next-generation bit and mark the element's active state changed. Remove clears the next-generation bit and removes the list entry. Walk/get iterate the list and filter by key and generation state.

## Dependencies
The file depends on nf_tables set extension helpers, generation masks, RCU list iteration, transaction commit locking, and small fixed-width key handling.

## Integration Points
`nft_set_bitmap_type` is selected by nftables set backend estimation only for key lengths up to two bytes and no per-element expressions. It provides O(1) lookup and O(1) space class estimates for small domains.

## Risks
The backend only supports `klen <= 2`; larger keys are rejected by estimate. The bitmap stores activity only by key, while the list stores actual extensions, so list and bitmap state must remain synchronized across transaction activate/deactivate/remove paths. Duplicate detection walks the list rather than relying solely on bitmap bits because extensions and generation state matter.

## Test/Build Signals
Tests should cover 8-bit and 16-bit key sets, insertion, duplicate insertion, activation, deletion abort/commit behavior, flush, get/walk output, estimate rejection for larger keys and expression-bearing sets, and lookup during generation transitions.

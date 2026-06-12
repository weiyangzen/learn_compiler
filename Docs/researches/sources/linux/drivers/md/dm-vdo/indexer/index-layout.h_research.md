# Research: sources/linux/drivers/md/dm-vdo/indexer/index-layout.h

## Purpose

This header exposes the storage-layout abstraction used by the UDS indexer. It deliberately hides `struct index_layout` internals while documenting that the layout is responsible for creating, validating, loading, saving, and replacing index storage structures.

## Important APIs/Data Structures

The only data structure exposed is the opaque `struct index_layout`. APIs cover lifecycle (`uds_make_index_layout`, `uds_free_index_layout`), backing-device replacement (`uds_replace_index_layout_storage`), state persistence (`uds_load_index_state`, `uds_save_index_state`, `uds_discard_open_chapter`), nonce access (`uds_get_volume_nonce`), and volume I/O opening (`uds_open_volume_bufio`).

## Control Flow

Callers first create a layout from `uds_configuration`, passing whether a new layout should be created or an existing one loaded. Once an index is active, the layout object provides volume-region I/O and acts as the root serializer/deserializer for saved index state. During suspend/close, callers save through this header; during recovery or load, callers restore through the same abstraction.

## Dependencies

It includes `config.h`, `indexer.h`, and `io-factory.h`. Those dependencies expose configuration, public index types such as `struct uds_index`, block-device concepts, and buffered I/O/dm-bufio declarations.

## Integration Points

`index.c` consumes this API to create the index layout, retrieve the volume nonce, save/load state, discard saved open chapters after a dirtying chapter close, replace storage, and free resources. Volume code integrates through `uds_open_volume_bufio`.

## Risks

Because the type is opaque, correctness rests on respecting the lifecycle ordering: create before use, do not retain dm-bufio clients after freeing/replacing layout storage, and save only after request processing has been drained. `uds_discard_open_chapter` is semantically important because it converts a clean saved state into one that requires recovery after the first subsequent chapter close.

## Test/Build Signals

Build coverage should catch signature drift against `index.c` and `volume` users. Runtime signals should include successful create/load paths, save/restore state, storage replacement during resume, and behavior when no valid save exists.

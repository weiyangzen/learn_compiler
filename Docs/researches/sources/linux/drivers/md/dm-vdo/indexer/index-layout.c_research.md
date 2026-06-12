# Research: sources/linux/drivers/md/dm-vdo/indexer/index-layout.c

## Purpose

This file owns the persistent layout of the UDS index on the backing block device. It computes region sizes from `uds_configuration`, creates new on-disk region tables, loads and validates existing tables, and coordinates save/load of the three saved state components: open chapter, volume index, and index page map. The layout format is block-oriented, with one super/config area, one volume area, two alternating save regions, and a seal region. Converted superblocks can carry `volume_offset` and `start_offset` so a retained volume can be shifted relative to the saved index.

## Important APIs/Data Structures

Public entry points are `uds_make_index_layout`, `uds_free_index_layout`, `uds_replace_index_layout_storage`, `uds_load_index_state`, `uds_save_index_state`, `uds_discard_open_chapter`, `uds_get_volume_nonce`, `uds_open_volume_bufio`, and `uds_compute_index_size`. Core private structures are `super_block_data`, `layout_region`, `region_table`, `index_save_layout`, `sub_index_layout`, `index_layout`, and `save_layout_sizes`. The file defines layout kind/type constants, magic values, superblock versions, and `INDEX_STATE_VERSION_301`.

## Control Flow

New layout creation flows through `compute_sizes`, `create_layout_factory`, `create_index_layout`, `initialize_layout`, `discard_index_state_data`, config writing, and superblock writing. Loading opens a buffered reader at the configured offset, reads the superblock `region_table`, validates magic/version/nonce/config, reconstructs the in-memory `index_layout`, and attempts to load both save slots. Save selection uses `select_oldest_index_save_layout`, invalidates that slot first, writes open chapter, per-zone volume index data, page map, then commits the save-region header last. Loading state chooses the latest valid save by timestamp and nonce.

## Dependencies

It depends on the listed `io-factory`, `open-chapter`, `volume-index`, `index-page-map`, and `indexer` APIs, plus configuration and geometry helpers. It uses encoded little-endian helpers, MurmurHash3 for nonces, kernel randomness/time, and VDO allocation/logging helpers.

## Integration Points

`index.c` calls `uds_make_index_layout`, `uds_load_index_state`, `uds_save_index_state`, and `uds_discard_open_chapter`. `volume` code obtains a `dm_bufio_client` for the volume region via `uds_open_volume_bufio`. `volume-index.c`, `open-chapter.c`, and `index-page-map.c` supply the component serializers that populate save regions.

## Risks

Save correctness depends on writing the save header last and invalidating the old slot before reuse. Region verification is strict about block ordering, kinds, instances, and payload sizes; any format drift must update both encoder and loader. Timestamp-based latest-save selection assumes monotonic enough millisecond time. Converted-superblock offset arithmetic is sensitive because readers and writers compensate with `volume_offset - start_offset`.

## Test/Build Signals

Useful validation includes create/load/save/reload cycles, corrupt magic/version/payload tests, partial-save interruption, alternating save-slot recovery, converted-superblock offset coverage, and `uds_compute_index_size` agreement with configured geometry. Kernel build signals include type checks around flexible allocations, endian encode/decode helpers, and `__must_check` return paths.

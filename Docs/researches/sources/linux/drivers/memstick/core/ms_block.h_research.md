# Research: sources/linux/drivers/memstick/core/ms_block.h

## Purpose
`ms_block.h` defines the private structures, constants, state-machine enums, and debug helpers used by the legacy MemoryStick block driver in `ms_block.c`. It captures the on-media boot-page layout and the in-memory driver state needed for FTL mapping, caching, and memstick TPC sequencing.

## Important APIs and Data Structures
- Media geometry and FTL constants include `MS_BLOCK_MAX_SEGS`, `MS_BLOCK_MAX_PAGES`, `MS_BLOCK_MAX_BOOT_ADDR`, `MS_BLOCK_INVALID`, `MS_MAX_ZONES`, `MS_BLOCKS_IN_ZONE`, and `MS_BLOCK_PART_SHIFT`.
- Error and metadata masks include `MEMSTICK_UNCORR_ERROR`, `MEMSTICK_CORR_ERROR`, `MEMSTICK_INT_ERROR`, `MEMSTICK_OVERWRITE_FLAG_NORMAL`, `MEMSTICK_OV_PG_NORMAL`, and `MEMSTICK_MANAGEMENT_FLAG_NORMAL`.
- Packed on-media structures are `struct ms_boot_header`, `struct ms_system_item`, `struct ms_system_entry`, `struct ms_boot_attr_info`, `struct ms_cis_idi`, and `struct ms_boot_page`.
- `struct msb_data` is the central per-card state. It stores memstick and block-layer handles, queue state, media properties, boot-block locations, FTL bitmaps, LBA mapping table, cache buffers, preallocated scatterlists, protocol register state, current transfer pointers, and state-machine bookkeeping.
- Enums `msb_readpage_states`, `msb_write_block_states`, `msb_send_command_states`, `msb_reset_states`, and `msb_par_switch_states` define legal state values consumed by the handlers in `ms_block.c`.

## Control Flow
This header has no executable control flow, but it defines the state vocabulary used by `msb_run_state_machine()`. The read, write, command, reset, and parallel-switch handlers in `ms_block.c` advance through these enum values while reusing fields in `struct msb_data` such as `regs`, `command_value`, `current_sg`, `current_page`, `state`, and `exit_error`.

The packed boot structures are read from the first boot pages and later converted from big-endian fields in the C file. The FTL fields in `struct msb_data` are populated after boot discovery and then used for every logical block access.

## Dependencies
- Requires memstick core declarations such as `struct memstick_dev`, `struct memstick_request`, `struct ms_register`, `struct ms_register_addr`, and protocol status bit definitions from `<linux/memstick.h>`, included by the C file before this header.
- Relies on block-layer types (`gendisk`, `request_queue`, `blk_mq_tag_set`, `hd_geometry`, `request`) and kernel infrastructure types (`scatterlist`, `timer_list`, `work_struct`, spinlocks, bitmaps) through the including compilation unit.

## Integration Points
- Provides private declarations shared only inside the legacy MemoryStick block implementation.
- Declares `msb_reset()` and `h_msb_default_bad()` for internal use before their definitions in `ms_block.c`.
- Encodes disk minor allocation policy with `MS_BLOCK_PART_SHIFT`, matching the `msblk%d` disk setup.
- Debug macros use the module-level `debug` symbol defined in `ms_block.c`.

## Risks
- Packed on-media structures must match the MemoryStick legacy format exactly; any field-size or endian mistake affects card discovery and FTL mapping.
- `struct msb_data` is broad and stateful, so changes to one subsystem such as cache, TPC state, or register-window handling can affect unrelated request paths.
- The debug macros depend on an external `debug` identifier, making this header tightly coupled to one C file.
- `MEMSTICK_MANAGEMENT_FLAG_NORMAL` ends with a continuation backslash; edits around that macro need care.

## Test and Build Signals
- Build coverage comes through compiling `ms_block.c`.
- Structural regressions are most likely to surface as compile errors for unknown fields or as probe failures while reading boot pages.
- Runtime validation should include legacy cards with different boot attributes, read-only cards, bad-block table processing, and parallel-switch-capable hosts.

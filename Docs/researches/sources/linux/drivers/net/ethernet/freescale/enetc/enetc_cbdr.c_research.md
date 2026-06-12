# Research: sources/linux/drivers/net/ethernet/freescale/enetc/enetc_cbdr.c

## Purpose
This file manages ENETC command buffer descriptor rings. It supports the legacy ENETC command ring used for MAC filters, RFS, RSS, and QoS command descriptors, and provides ENETC4 wrappers that initialize NTMP-backed control BD rings for newer table-management operations.

## Important APIs and Data Structures
- `enetc_setup_cbdr()` / `enetc_teardown_cbdr()` allocate, program, enable, disable, and free a legacy `struct enetc_cbdr`.
- `enetc_send_cmd()` synchronously posts one `struct enetc_cbd` and waits for hardware completion.
- `enetc_clear_mac_flt_entry()`, `enetc_set_mac_flt_entry()`, `enetc_set_fs_entry()` build specific command descriptors.
- `enetc_get_rss_table()` / `enetc_set_rss_table()` use class 3 command descriptors for legacy RSS table access.
- `enetc4_setup_cbdr()` / `enetc4_teardown_cbdr()` connect `struct enetc_si::ntmp_user` to `ntmp_init_cbdr()` / `ntmp_free_cbdr()`.
- `enetc4_get_rss_table()` / `enetc4_set_rss_table()` call NTMP RSST helpers.

## Control Flow
Legacy setup allocates coherent DMA memory sized by descriptor count, verifies 128-byte alignment, stores producer/consumer/mode register pointers, configures coherent cache attributes, writes ring base/length registers, initializes indexes, and enables the ring.

`enetc_send_cmd()` checks that the ring exists, cleans completed entries if the ring is full, copies the caller descriptor into the next slot, advances the producer index, polls the consumer index with a microsecond delay, copies the writeback descriptor to the caller, and cleans descriptors.

RSS access allocates aligned command data memory, optionally copies the table into the DMA buffer, posts a read or write command, then copies results back for reads. ENETC4 RSS access bypasses legacy class-3 commands and uses NTMP.

## Dependencies
- Uses `struct enetc_hw`, `struct enetc_si`, `struct enetc_cbd`, and register macros from `enetc.h`/`enetc_hw.h`.
- Uses DMA coherent allocation and command data helpers (`enetc_cbd_alloc_data_mem()` / `enetc_cbd_free_data_mem()`) defined outside this file.
- ENETC4 paths depend on NTMP structures and functions from `ntmp.c` and NTMP headers.

## Integration Points
- PF and VF probe paths call `enetc_setup_cbdr()` before using RFS/RSS command descriptors.
- Legacy PF code clears RFS/RSS memory through `enetc_set_fs_entry()` and `enetc_set_rss_table()`.
- QoS and ethtool RX classification share `enetc_send_cmd()` for command-descriptor programming.
- ENETC4 PF initializes `si->ntmp_user` through this file before MAFT/RSST access.

## Risks
- The legacy ring requires 128-byte DMA alignment; allocation succeeds but misalignment returns `-EINVAL`.
- `enetc_send_cmd()` is synchronous and uses busy polling because callers may hold `rtnl_lock()`.
- Ring use is not internally mutex-protected in the legacy path; callers must avoid concurrent command submissions or rely on higher-level serialization.
- RSS table count validation only checks a lower bound for legacy access, while hardware expects the full table size.
- Descriptor writeback status is warned during clean but only timeout errors are directly returned by `enetc_send_cmd()`.

## Test and Build Signals
- Build validation should cover both legacy and ENETC4 configurations because the file exports both sets of symbols.
- Runtime tests should verify command ring setup/teardown, MAC filter add/delete, RFS entry programming, legacy RSS get/set, ENETC4 NTMP RSS get/set, and failure handling on ring timeout.
- DMA alignment, command status warnings, and teardown after partial probe failure are important hardware-facing signals.

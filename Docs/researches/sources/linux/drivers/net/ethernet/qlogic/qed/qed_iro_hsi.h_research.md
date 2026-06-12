# Research: sources/linux/drivers/net/ethernet/qlogic/qed/qed_iro_hsi.h

## Purpose
`qed_iro_hsi.h` defines generated Internal RAM Offset identifiers and convenience macros for computing storm RAM/GTT offsets and sizes. It translates entries from the device's `IRO` array into named offsets for Ethernet, LL2, storage, RDMA/RoCE, TOE, overlay, queue statistics, producer/consumer rings, and assert-level configuration.

## Important APIs and Data Structures
- The top-level enum indexes entries in `IRO`, including flow control, packet duplication, LL2 stats, ETH producer/stat areas, iSCSI stats, SCSI BDQ producers, TOE producers, RDMA assert levels, RoCE stats, overlay buffer addresses, and Xstorm PQ info.
- Offset macros combine `IRO[index].base` with multiplier fields `m1` and `m2` for PF ids, VF ids, queue ids, BDQ ids, stat ids, or RSS ids.
- Size macros expose `IRO[index].size` for callers that copy or validate structured storm memory.
- `E4_IRO_ARR_OFFSET` declares the chip-specific start index used by `qed_init_iro_array`.

## Control Flow
This header contains no executable control flow. Callers first ensure `cdev->iro_arr` points to the generated table, then use macros such as `TSTORM_ISCSI_RX_STATS_OFFSET(pf_id)` or `XSTORM_PQ_INFO_OFFSET(pq_id)` to construct GRC addresses relative to a storm RAM window.

## Dependencies
The header includes Linux types and relies on an `IRO` macro or pointer being visible in the including context. Its values correspond to the static `iro_arr` initialized in `qed_init_ops.c` and to firmware HSI layout definitions for storm RAM structures.

## Integration Points
`qed_init_fw_funcs.c` uses IRO macros for PQ info RAM, RDMA assert levels, and overlay buffer address locations. `qed_iscsi.c` uses iSCSI stats offsets. LL2, Ethernet, RDMA, VF, and storage modules use the corresponding producer, stat, and control offsets. The file is a shared ABI map between driver code and firmware memory layout.

## Risks
The macros are only correct if the runtime IRO table matches the firmware image and hardware generation. A wrong enum order, base, multiplier, or size silently redirects reads/writes to the wrong storm RAM address. Some names include typos, such as `MSTORM_QUEUE_STAT_SIZ`, that users must match exactly. Callers must add the proper storm BAR base themselves.

## Test and Build Signals
Build success confirms all named IRO identifiers used by modules are present. Runtime validation comes from successful stats reads, correct queue producer/consumer operation, working overlay initialization, and absence of firmware assertions caused by bad internal RAM offsets.

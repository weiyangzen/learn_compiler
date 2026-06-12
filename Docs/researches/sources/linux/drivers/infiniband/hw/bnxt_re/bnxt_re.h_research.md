# Research: sources/linux/drivers/infiniband/hw/bnxt_re/bnxt_re.h

## Purpose
`bnxt_re.h` is the central private header for the `bnxt_re` RoCE driver. It defines module identity, resource constants, the top-level device object, recovery/debug/pacing state, and cross-file helper declarations used by verbs, debugfs, counters, and main driver code.

## Important APIs/Data Structures
- `struct bnxt_re_dev` embeds `struct ib_device` and owns netdev/auxiliary-device links, firmware channel `rcfw`, notification queues, qplib resources, device attributes, privileged DPI, QP list, GSI context, stats, pacing state, debugfs dentries, hash tables, congestion-control config, board/VPD data, and RoCE mirror state.
- `struct bnxt_re_nq_record` stores MSI-X entries, notification queues, count, and a load lock.
- `struct bnxt_re_gsi_context` tracks QP1/shadow-QP support and per-shadow-QP entries.
- `struct bnxt_re_pacing` stores doorbell pacing register/page state and synchronization.
- Helper macros and constants cover MR size/page support, PF/VF reservations, QP stall threshold, default ACK delay, MSI-X limits, hash sizes, chip generation, and context sizes.
- Declared functions include PMA counter assignment, HWRM VNIC allocation/configuration/free, pacing alert, and exported uAPI definitions.

## Control Flow
The header itself has only inline helpers. `bnxt_re_chip_gen_p7()` classifies chip numbers; `rdev_to_dev()` safely maps the driver object to the embedded ibdev device; `bnxt_re_set_pacing_dev_state()` mirrors detach error state into pacing data; `bnxt_re_read_context_allowed()` gates context reads on chip generation and HWRM interface version.

## Dependencies
It includes RDMA uverbs definitions, local `hw_counters.h`, Linux hashtable support, and Broadcom/qplib symbols made visible through other included compilation units. It relies on BNXT Ethernet definitions such as `BNXT_MAX_ROCE_MSIX` and chip-number constants.

## Integration Points
Almost every listed `bnxt_re` source includes this header to access `struct bnxt_re_dev` and shared constants. `ib_verbs.c` uses resource limits, GSI context, pacing, and qplib resources; `debugfs.c` reads stats, QP lists, and config dentries; `hw_counters.c` fills PMA and RDMA stats from `rdev->stats` and `qplib_ctx`.

## Risks
- `struct bnxt_re_dev` is a wide ownership hub; lifecycle ordering must ensure embedded qplib resources, debugfs dentries, workqueues, and netdev pointers are valid before consumers run.
- Bit positions in `flags` are shared across files and must not collide.
- Chip-generation helpers directly affect feature gates; incorrect classification can enable unsupported firmware paths.
- Context-size constants must match firmware layouts for read-context debug or diagnostic paths.

## Test/Build Signals
Builds verify that all shared declarations agree across driver files. Runtime signals include successful device probe, RDMA registration, debugfs creation/removal, QP/CQ/SRQ lifecycle operation, stats queries, and safe recovery/detach behavior.

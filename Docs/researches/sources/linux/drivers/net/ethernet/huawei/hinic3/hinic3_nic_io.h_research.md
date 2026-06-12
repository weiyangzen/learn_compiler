# Research: sources/linux/drivers/net/ethernet/huawei/hinic3/hinic3_nic_io.h

## Purpose
This header defines the public NIC IO queue contract for the HINIC3 driver. It exposes shared SQ/RQ queue metadata, doorbell encoding, dynamic queue-pair parameters, NIC IO state, and lifecycle APIs used by netdev, TX, RX, RSS, and hardware-configuration code.

## Important APIs and Data Structures
`struct hinic3_io_queue` wraps a `struct hinic3_wq` with queue id, owner bit, MSI-X entry index, doorbell base, and SQ hardware consumer-index address. `struct hinic3_dyna_qp_params` carries queue count, SQ depth, RQ depth, and allocated SQ/RQ arrays during queue reconfiguration. `struct hinic3_nic_io` stores active SQ/RQ arrays, maximum and current queue counts, coherent CI table base/DMA address, SQ/RQ doorbell bases, RX buffer size, and feature capability. Inline helpers expose local SQ CI/PI and hardware CI reads. `hinic3_write_db` builds and writes a 64-bit doorbell with queue id, class-of-service, data-path flag, and high producer-index bits.

## Control Flow
Callers allocate and initialize NIC IO through the `.c` lifecycle functions, then use the inline queue helpers during TX completion, TX posting, and RX buffer refill. Doorbells are written after WQ producer indices have been advanced and descriptors have been populated. `DB_ADDR` selects a doorbell lane from the low producer-index byte.

## Dependencies
The header includes Linux bitfield helpers and `hinic3_wq.h`. It depends on common HINIC3 definitions for WQ operations, endian conversions, I/O write helpers, and queue page layout. It forward-declares `struct hinic3_nic_dev` to avoid pulling in netdev-private definitions.

## Integration Points
`hinic3_tx.c` uses `hinic3_write_db`, SQ PI/CI helpers, and SQ WQEBB sizing. `hinic3_rx.c` uses RQ WQ sizing and RQ doorbells. `hinic3_nic_io.c` fills the structures declared here. Other HINIC3 setup code uses the lifecycle prototypes to connect queue allocation with firmware context setup.

## Risks
The doorbell layout is hardware ABI and uses a cast from `struct hinic3_nic_db` to `u64`; field order and alignment must remain stable. SQ local index helpers assume power-of-two queue depth and valid `idx_mask`. Hardware CI reads require `cons_idx_addr` to point into a live coherent table.

## Test/Build Signals
Compile-time signals include successful inclusion by TX/RX/NIC IO files and no bitfield-width warnings. Runtime signals include correct doorbell writes, advancing hardware CIs, no queue stalls from wrong PI high bits, and no invalid memory access when queues are stopped or torn down.

# Research: sources/linux/drivers/net/ethernet/hisilicon/hns/hns_dsaf_rcb.h

## Purpose
`hns_dsaf_rcb.h` defines the RCB ring/common interface for the HNS DSAF driver. It captures IRQ layout, ring descriptor limits, coalescing limits/defaults, BD size encodings, stats structures, RCB common/ring control blocks, and the exported RCB hardware/stat APIs.

## Important APIs/Data Structures
Important constants include `HNS_RCB_IRQ_NUM_PER_QUEUE`, TX/RX IRQ indices, ring descriptor bounds, coalescing min/max/default values, `HNS_RCB_CLK_FREQ_MHZ`, dump/stat counts, and TSO mode constants. `enum rcb_int_flag` identifies TX/RX interrupt classes. `struct hns_ring_hw_stats` stores accumulated ring/PPE packet counters. `struct ring_pair_cb` wraps one `hnae_queue` plus RCB metadata such as global index, IRQs, port-in-common, and stats. `struct rcb_common_cb` stores common MMIO base, physical base, DSAF owner, VF/queue sizing, descriptor count, ring count, and a counted flexible array of ring pairs.

## Control Flow
The header has no executable flow, but it defines the object model used by RCB initialization: a common block owns many ring pairs, each ring pair owns one `hnae_queue` with RX and TX rings. Callers allocate/configure common blocks, initialize common hardware, initialize rings, then use IRQ/control/stat APIs during netdev open, NAPI polling, ethtool operations, and reset.

## Dependencies
It includes Linux netdevice/platform headers plus `hnae.h` and `hns_dsaf_main.h`. The API assumes HNAE ring/queue data structures and DSAF mode/version definitions. Implementations use MMIO helpers from the register header via included DSAF main dependencies.

## Integration Points
PPE initialization depends on RCB common setup and commit functions. The HNS netdev driver consumes `hnae_queue` objects inside `ring_pair_cb` for DMA descriptors and NAPI/IRQ handling. Ethtool paths aggregate RCB stats, strings, and register dump lengths. AE operations expose coalescing, queue reset, ring enable, and interrupt methods backed by these declarations.

## Risks
Several constants encode hardware ABI limits; changing them can corrupt descriptor programming or ethtool validation. The flexible-array `ring_pair_cb[]` requires `struct_size()` allocation with the correct ring count. Coalescing ranges must match both ethtool reporting and setter validation. The v1/v2 interrupt helper split requires callers to select the correct implementation for their hardware.

## Test/Build Signals
Compile-time validation includes no prototype mismatches between this header and `hns_dsaf_rcb.c`. Runtime validation includes correct queue count, valid IRQ assignment, successful ring open/close, stable coalescing settings, and ethtool stats/register counts matching the constants declared here.

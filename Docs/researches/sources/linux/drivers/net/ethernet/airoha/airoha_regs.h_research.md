# Research: sources/linux/drivers/net/ethernet/airoha/airoha_regs.h

## Purpose
`airoha_regs.h` defines the FE, GDM, CDM, PPE, multicast, QDMA, descriptor, QoS, and metering register offsets and bit fields used by the Airoha Ethernet driver. It is the hardware register contract for implementation files.

## Important APIs and Data Structures
The file is macro-heavy. FE/GDM/CDM macros define base addresses, reset bits, WAN/LAN MAC registers, PSE queue reservation registers, VIP pattern registers, GDM forwarding/ingress/length/loopback controls, source-port fields, and MIB counters.

PPE macros define global enable/config bits, flow feature masks, table configuration, SRAM/DRAM sizing fields, bind age/rate fields, hash seed, default CPU port fields, MTU fields, SRAM RAM-control access, and UPDMEM access for per-port MAC programming.

QDMA macros define global configuration, interrupt status/enable banks, RX/TX coherent and done interrupt masks, TX IRQ queues, TX/RX ring base/index registers, scatter configuration, queue close controls, counter registers, scheduler and TRTCM metering controls, and descriptor bit fields.

Two packed hardware-visible descriptor structures are defined: `struct airoha_qdma_desc` for normal QDMA descriptors and `struct airoha_qdma_fwd_desc` for hardware forwarding descriptors.

## Control Flow
This header has no executable flow. Its macros enable implementation code to select register banks by PPE instance, GDM/CDM port, QDMA interrupt bank, and ring index. The computed offsets are used by read/modify/write helpers in Airoha implementation files.

## Dependencies
The file depends only on Linux types and common bit macros. It is consumed by Airoha implementation files that provide MMIO accessors and field packing/extraction.

## Integration Points
`airoha_ppe.c` uses PPE table, hash, age, MTU, CPU-port, RAM-control, and UPDMEM macros. Main Ethernet/QDMA code outside this subset is expected to use the QDMA ring, interrupt, descriptor, GDM, PSE, and QoS definitions. `airoha_eth.h` defines descriptor-owning structures that correspond to the descriptor layouts in this register header.

## Risks
Register macros encode hardware-specific offsets and bit positions; incorrect values can silently corrupt device configuration. Several macros compute offsets with conditional expressions, so invalid port/PPE/ring numbers may map to unintended registers rather than failing. Descriptor layouts and endian annotations must match device DMA expectations. Long interrupt masks split RX queues across banks, making off-by-one errors likely in queue-to-interrupt mapping code.

## Test and Build Signals
Build signals are mostly compile-time: successful inclusion by Airoha sources and no type/bit macro errors. Runtime signals include QDMA reset and ring setup succeeding, expected interrupt bank behavior, readable GDM MIB counters, successful PPE SRAM entry reads/writes, and correct MTU/CPU-port programming across EN7581 and AN7583 variants.

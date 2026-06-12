# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/arc/gaudi2_arc_common_packets.h

## Purpose
This header defines common Gaudi2 ARC-side identifiers for embedded CPUs and ARC memory regions. Despite the filename, it is not a packet-struct header in the same style as `gaudi_packets.h`; it is a topology and address-region catalog for ARC firmware and host code that communicates with ARC-managed blocks.

## Important APIs/data structures
Primary enums:
- Anonymous `enum` of `CPU_ID_*` constants: enumerates scheduler ARCs, TPC QMAN ARCs, MME QMAN ARCs, EDMA/PDMA/ROT/NIC QMAN ARCs, plus `CPU_ID_MAX`, `CPU_ID_SCHED_MAX`, `CPU_ID_ALL`, and `CPU_ID_INVALID`.
- `enum arc_regions_t`: enumerates ARC-visible regions such as SRAM, CFG, multiple HBM-backed regions, DCCM, PCIe, several general-purpose windows, and `LBU`.

Important semantic details:
- CPU IDs encode actual chip placement comments like `DCORE0_TPC0` or `NIC3_1`, so the enum doubles as a topology map.
- Region comments describe how ARC virtual regions are backed by auxiliary extension registers like `AUX_SRAM_LSB_ADDR`, `AUX_CFG_MSB_ADDR`, `AUX_HBM*_OFFSET`, and corresponding ARC address windows from `0x1000_0000` upward.

## Control flow
The header is data-only, but it defines routing decisions:
1. Control software identifies a target ARC by `CPU_ID_*`.
2. Memory accesses or firmware configuration choose an `arc_regions_t` slot.
3. Auxiliary registers program the backing physical base or offset for that region.

This is dispatch and address-translation control flow rather than command execution flow.

## Dependencies
Direct dependencies:
- None.

Implicit dependencies:
- ARC firmware and host-side ARC management code.
- Auxiliary register headers that expose the `AUX_*` registers referenced in comments.
- Scheduling or mailbox systems that address specific ARC CPUs by ID.

## Integration points
- Gaudi2 firmware loaders and ARC bootstrapping.
- ARC-targeted command/routing systems.
- Auxiliary MMIO programming for region mapping.

The comments explicitly link this file to ARC AUX register definitions, making it a semantic companion to the Gaudi2 ARC AUX headers.

## Risks
- CPU IDs are protocol identifiers across host and firmware boundaries; any renumbering would be disruptive.
- Region `0` is spelled `ARC_REGION0_UNSED`, which looks like a typo but is part of the exported symbol name and therefore may not be safely changed.
- Comments note one CPU ID is “Never present,” so callers must not assume every enumerated ARC corresponds to live hardware.

## Test/build signals
- Compile-time use is straightforward.
- Runtime validation would include ARC bring-up, mailbox routing, and address-window mapping tests.
- The rich comments are a strong signal that this file is intended as authoritative topology metadata, not just a loose enum list.


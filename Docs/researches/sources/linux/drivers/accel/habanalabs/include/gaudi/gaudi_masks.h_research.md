# Research: sources/linux/drivers/accel/habanalabs/include/gaudi/gaudi_masks.h

## Purpose
This header collects Gaudi-specific bit masks, shifts, and composite field macros used to program and interpret registers across queue managers, reset logic, idle detection, RAZWI decoding, MMU fault capture, sync managers, PCIe helpers, and assorted low-level blocks. It is a semantic layer above raw register-address headers.

## Important APIs/data structures
There are no functions or structs, but several macro families matter:
- Composite queue-manager configuration masks such as `PCI_DMA_QMAN_ENABLE`, `HBM_DMA_QMAN_ENABLE`, `QMAN_TPC_ENABLE`, `QMAN_MME_ENABLE`, `NIC_QMAN_ENABLE`, and trusted/protection helpers.
- Global error and power-gating helpers for queue managers, including `*_GLBL_ERR_CFG_*` masks and `QMAN_*_CGM_*`.
- Reset-domain masks and shifts: `CFG_RST_*`, `UNIT_RST_*`, and grouped masks for TPC/MME/HBM/NIC/SM/IF/DMA/CPU/MMU.
- Idle detection helpers: `IS_DMA_IDLE`, `IS_TPC_IDLE`, `IS_MME_IDLE`.
- RAZWI initiator encoding: `enum axi_id`, `RAZWI_INITIATOR_*` shifts/masks, plus many predefined topology IDs.
- Fault/status field masks for PSOC ETR, STLB invalidation, MMU error captures, QM arbitration errors, PCIe FLR control, sync-manager monitor state, and TPC QM fence status.

The file directly includes `asic_reg/gaudi_regs.h`, so many composite macros are built with `FIELD_PREP()` against generated field definitions from that include.

## Control flow
This file has no executable logic beyond macro expansion, but it shapes control flow in surrounding code:
1. Initialization code builds register values using the composite enable/protection macros.
2. Reset code selects domains by combining mask groups and shifts from this file.
3. Polling code uses the `IS_*_IDLE` helpers to decide when engines are quiescent.
4. Fault handlers decode MMU, QM, or sync-manager status bits using the shift/mask constants.
5. RAZWI/error-report code reconstructs initiator identity from AXI and topology fields.

## Dependencies
Direct dependencies:
- `asic_reg/gaudi_regs.h`.
- Linux-style bit helpers such as `FIELD_PREP`, `BIT_MASK`, and `GENMASK`, expected to be available through transitive includes in normal kernel builds.

Implicit dependencies:
- All MMIO programming code that needs correctly packed field values.
- Register address headers referenced alongside these masks.

## Integration points
- Device bring-up and queue-manager configuration.
- Reset sequencing.
- Idle polling and shutdown.
- Error handling for RAZWI, MMU, PCIe, and arbitration faults.
- Sync object / monitor management.

This file is one of the main semantic glue layers between generated register definitions and handwritten driver logic.

## Risks
- Heavy macro composition means errors propagate widely and are hard to localize.
- Many macros are based on field names from other generated headers, so regenerated register headers could break this file silently if names change.
- Some helpers embed topology assumptions, especially the RAZWI initiator IDs, which are specific to the Gaudi floorplan.
- Inclusion order matters because the file assumes supporting bit-manipulation macros exist.

## Test/build signals
- Compile-time breakage is a meaningful signal here because missing field names or mask macros will fail fast.
- Runtime validation is still required for reset sequencing, QM programming, and fault decoding.
- The presence of compact helpers like `IS_*_IDLE` and grouped reset masks suggests this file is widely used in polling and init paths.


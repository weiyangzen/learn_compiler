# Research: sources/linux/drivers/dma/ti/k3-udma.h

## Purpose
This header is the private contract shared by the K3 UDMA core driver, its included private-export shim, and the glue layer. It defines register offsets and bitfields for K3 UDMA-family runtime blocks, capability-decode macros for UDMA/BCDMA/PKTDMA variants, the `struct udma_tisci_rm` firmware-resource container, and the prototypes for the private helper APIs exported from the core driver.

## Important APIs and Data Structures
- Register definitions:
  - global registers such as `UDMA_REV_REG`, `UDMA_PSIL_TO_REG`, `UDMA_CAP_REG(i)`
  - runtime channel registers such as `UDMA_CHAN_RT_CTL_REG`, `UDMA_CHAN_RT_PEER_RT_EN_REG`, and byte/packet counters
- Capability decode macros:
  - UDMA: `UDMA_CAP2_TCHAN_CNT`, `UDMA_CAP2_ECHAN_CNT`, `UDMA_CAP2_RCHAN_CNT`, `UDMA_CAP3_RFLOW_CNT`, `UDMA_CAP3_HCHAN_CNT`, `UDMA_CAP3_UCHAN_CNT`
  - BCDMA: `BCDMA_CAP2_*`, `BCDMA_CAP3_*`, `BCDMA_CAP4_*`
  - PKTDMA: `PKTDMA_CAP4_TFLOW_CNT`
- Bitfield macros define runtime enable, teardown, pause, forced teardown, peer enable, and peer idle semantics for channel registers.
- PDMA static-TR helpers:
  - `PDMA_STATIC_TR_X/Y` packing
  - `PDMA_STATIC_TR_XY_ACC32`, `PDMA_STATIC_TR_XY_BURST`
  - `PDMA_STATIC_TR_Z()`
- `K3_ADDRESS_ASEL_SHIFT` documents that special address-space selection is encoded in upper address bits for CPPI5-visible addresses.
- `enum udma_rm_range` identifies TI-SCI-managed resource categories: BCHAN, TCHAN, RCHAN, RFLOW, and TFLOW.
- `struct udma_tisci_rm` groups the TI-SCI handle, UDMAP ops, PSI-L ops, device IDs, and discovered resource-range descriptors used during probe and runtime configuration.
- Function prototypes cover:
  - PSI-L pair/unpair
  - device/ringacc/TI-SCI accessors
  - resource reservation and flow-range allocation
  - runtime register access for TCHAN and RCHAN
  - PKTDMA-family helpers for IRQ lookup

## Control Flow
- This file does not implement control flow itself, but its definitions shape multiple critical flows:
  - `k3-udma.c` uses the capability macros while parsing MMR capability registers during probe.
  - Both `k3-udma.c` and `k3-udma-glue.c` program runtime registers using the offset and bitfield macros defined here.
  - Address conversion helpers in the glue layer rely on `K3_ADDRESS_ASEL_SHIFT`.
  - TI-SCI setup code fills and consumes `struct udma_tisci_rm` during resource discovery and channel configuration.

## Dependencies
- Pulls in `linux/soc/ti/ti_sci_protocol.h` for TI-SCI handle, UDMAP ops, PSI-L ops, and resource descriptor types.
- Forward-declares `struct udma_dev`, `struct udma_tchan`, `struct udma_rchan`, and `struct udma_rflow` so clients can use pointers without seeing the full structure layouts.
- Assumes standard kernel macros such as `BIT()` and `GENMASK()` are available through including translation units.

## Integration Points
- `k3-udma.c` is the primary producer of the functions declared here.
- `k3-udma-private.c` provides the symbol-export layer matching these declarations.
- `k3-udma-glue.c` is the main external consumer inside this source subset, using both the register definitions and the exported prototypes.
- Any additional TI-internal driver that needs low-level access to UDMA resources can include this header and consume the exported helper APIs.

## Risks
- The header mixes three related but different controller families; using the wrong capability or IRQ offset macro for a given controller type would mis-size resources or compute invalid interrupt indices.
- Register and bitfield constants are low-level hardware contracts. If they diverge from the TI technical reference manuals or firmware expectations, failures will manifest as silent hardware misbehavior rather than type errors.
- The prototypes intentionally expose internal resource operations. Callers must honor core-driver allocation and teardown discipline or they can corrupt shared resource maps.

## Test/Build Signals
- Build-time signal is straightforward: this header must stay consistent with the structures and exported functions in `k3-udma.c`/`k3-udma-private.c`.
- Runtime signal is indirect: successful probe/resource sizing, valid ring and IRQ programming, and correct enable/teardown behavior all depend on these register and capability definitions being accurate.
- There are no tests in the header itself; confidence comes from downstream driver behavior and symbol compatibility.

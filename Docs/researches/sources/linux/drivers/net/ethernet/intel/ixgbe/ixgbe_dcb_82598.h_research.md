# Research: sources/linux/drivers/net/ethernet/intel/ixgbe/ixgbe_dcb_82598.h

## Purpose

`ixgbe_dcb_82598.h` defines the 82598-specific DCB register bit fields and declares the 82598 DCB hardware-programming APIs. It is the hardware-family contract used by generic DCB code when the MAC type is `ixgbe_mac_82598EB`.

## Important APIs and Data Structures

The header does not define new structures. It defines 82598 DCB register masks and shifts for descriptor/data arbiter control, Rx user-priority mapping, Rx and Tx TC credit registers, packet-buffer sizes, Rx DMA control, and Tx packet-buffer division. Declared functions configure PFC, Rx arbiter, Tx descriptor arbiter, Tx data arbiter, and the full 82598 DCB hardware sequence.

## Control Flow

The header's declarations support two call patterns. Full CEE configuration calls `ixgbe_dcb_hw_config_82598`, which applies all DCB blocks. IEEE ETS or partial DCB paths can call the lower-level arbiter or PFC functions directly through generic dispatchers. Register constants in this header determine how the implementation packs refill credits, max credits, BWG IDs, and strict-priority flags into 82598 hardware registers.

## Dependencies

This header is consumed by `ixgbe_dcb.c`, `ixgbe_dcb_82598.c`, and `ixgbe_dcb_nl.c`. It depends on base ixgbe register macros from included driver headers in the C files, but itself contains only constants and prototypes.

## Integration Points

`ixgbe_dcb.c` includes this header so it can route 82598 MACs to the correct implementation. `ixgbe_dcb_82598.c` includes it for the bit definitions used during MMIO writes. Netlink DCB code includes it alongside the 82599 header for DCB capability and hardware integration.

## Risks

Any incorrect shift or bit mask here directly misprograms the 82598 arbitration or PFC registers. The constants encode hardware-specific assumptions, including packet-buffer sizes and TSO expansion behavior, so they should not be reused for later MAC families. Because the prototypes accept raw arrays, callers must supply arrays sized and validated for `MAX_TRAFFIC_CLASS`.

## Test and Build Signals

Build signals include successful compilation of both generic DCB and 82598 DCB implementation files. Runtime validation requires 82598EB DCB bring-up, per-TC bandwidth enforcement, PFC enablement, and queue-statistics mapping checks, because the header's register packing is only meaningfully tested through hardware behavior.

# Research: sources/linux/drivers/net/ethernet/intel/ixgbe/ixgbe_dcb_82599.h

## Purpose

`ixgbe_dcb_82599.h` defines 82599-family DCB register masks, shifts, and prototypes. It is the hardware-specific declaration layer used to program DCB arbitration and PFC on 82599, X540, X550, and related ixgbe MACs.

## Important APIs and Data Structures

The header defines bit masks for `RTTDCS`, receive and transmit UP-to-TC mapping shifts, `RTRPT4C`, `RTRPCS`, `RTTDT2C`, `RTTPT2C`, `RTTPCS`, and DCB-specific secure Tx IFG state. It declares functions for PFC configuration, Rx arbiter configuration, Tx descriptor arbiter configuration, Tx data arbiter configuration, and full 82599 DCB hardware configuration.

The prototypes use `struct ixgbe_hw`, per-TC `u16` credit arrays, per-TC `u8` BWG and priority arrays, and user-priority-to-TC arrays.

## Control Flow

The header itself has no executable control flow. Its constants define how implementation code disables arbiters, writes UP-to-TC maps, packs refill/max credits and BWG IDs, marks group or link strict priority, and re-enables arbitration. The full hardware config prototype supports the generic DCB dispatcher, while lower-level prototypes support ETS-only and PFC-only reconfiguration.

## Dependencies

The header is included by `ixgbe_dcb.c`, `ixgbe_dcb_82599.c`, and `ixgbe_dcb_nl.c`. It depends on surrounding ixgbe definitions for `struct ixgbe_hw`, register accessor macros, and register address macros that are available in the C translation units.

## Integration Points

Generic DCB code routes 82599-family hardware to the functions declared here. The implementation uses this header to pack hardware register values. Netlink-driven DCB changes eventually invoke these functions through the generic dispatch layer. The UP-to-TC mapping constants are also mirrored by the generic readback helper for `RTRUP2TC`.

## Risks

Register constants here are hardware-generation specific. Incorrect masks or shifts can silently corrupt arbitration, priority mapping, or PFC state. The same implementation covers multiple MAC generations with subtle capability differences, so constants must be checked against all supported devices before reuse. The prototypes expose raw array pointers, leaving validation to callers.

## Test and Build Signals

Build signals include successful DCB builds for the 82599-family implementation. Runtime signals include correct register programming for ETS and PFC, expected priority mapping readback, valid strict-priority behavior, and no regressions across 82599EB, X540, X550, X550EM_x, and x550em_a hardware variants.

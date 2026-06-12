# Research: sources/linux/drivers/memory/renesas-rpc-if-regs.h

## Purpose
This header defines register offsets and bitfield helper macros for the Renesas RPC Interface, covering common, direct-read, manual SPI, PHY, dummy-cycle, data-read-enable, and interrupt-related registers.

## Important APIs/Data Structures
There are no C structures or functions. The public surface is a set of `RPCIF_*` register offset macros and field macros such as `RPCIF_CMNCR_MD`, `RPCIF_DRENR_*`, `RPCIF_SMENR_*`, `RPCIF_PHYCNT_*`, `RPCIF_PHYOFFSET*`, and `RPCIF_PHYINT_WPVAL`. Macros mask input values and shift them into hardware bit positions.

## Control Flow
The header has no executable flow. It is consumed by RPC-IF controller code that composes register values for memory-mapped/direct read and manual SPI transactions.

## Dependencies
It depends on `<linux/bits.h>` for `BIT()` and related bit helpers. Several macros use `GENMASK`, so including code must ensure the appropriate bit macro definitions are available through kernel headers.

## Integration Points
This file is a shared register contract for Renesas RPC-IF users, likely flash or memory-interface drivers. Comments identify SoC-specific fields for R-Car and RZ/G2 variants, which downstream code must apply conditionally.

## Risks
Because field macros silently mask inputs, invalid values may be truncated rather than rejected. Some registers are available only on selected SoCs, so writing them unconditionally can break older hardware. The `RPCIF_PHYCNT_STRTIM()` macro has split bit placement and is easy to misuse without the comment context.

## Test/Build Signals
Build validation comes from downstream RPC-IF drivers compiling with this header. Runtime confidence requires register read/write tests on each supported SoC family, especially direct-read setup, manual mode transactions, PHY calibration, and write-protect interrupt handling.

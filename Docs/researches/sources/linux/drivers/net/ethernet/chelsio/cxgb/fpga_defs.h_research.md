# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb/fpga_defs.h

## Purpose

`fpga_defs.h` describes register offsets and bitfields for FPGA-based Chelsio cxgb hardware paths. It covers FPGA PCI-X interrupt registers, TP and memory-controller interrupt aliases, GMAC interrupt registers, an MI0 MDIO-like interface, and an FPGA GMAC register block. The file is a constants-only hardware contract.

## Important APIs/Data Structures

- `FPGA_PCIX_ADDR_VERSION` and `FPGA_PCIX_ADDR_STAT` identify FPGA PCI-X status/version registers.
- `FPGA_PCIX_INTERRUPT_*`, `FPGA_TP_INTERRUPT_*`, and `FPGA_GMAC_INTERRUPT_PORT*` define interrupt cause/enable masks for SGE, TP, MC3/MC4/MC5, GMAC, and PCI-X blocks.
- `A_MI0_CLK`, `A_MI0_CSR`, `A_MI0_ADDR`, `A_MI0_DATA_EXT`, and `A_MI0_DATA_INT` define the FPGA MI0 management interface.
- MI0 bitfield macros encode clock dividers, poll/preamble/interrupt/busy/MDIO bits, and PHY/register addresses.
- `A_GMAC_*` offsets and `F_MAC_*`/`V_MAC_*` macros define FPGA GMAC control, MAC address, jumbo length, pause, multicast filter, remote register, backoff, and FIFO threshold controls.
- `MAC_REG_ADDR()` and related `MAC_REG_*()` macros calculate per-port GMAC register offsets.

## Control Flow

This header contains no functions. Its values are used by FPGA support code to acknowledge or enable interrupts, configure management-interface transactions, program GMAC mode bits, and compute per-port GMAC register addresses from a port index and a local register offset.

## Dependencies

The header is self-contained. It assumes the usual cxgb macro convention where `S_` gives a bit shift, `M_` a mask, `V_` constructs an encoded value, `G_` extracts a value, and `F_` marks a single-bit flag.

## Integration Points

Although the listed C files focus mostly on ASIC paths, this header provides the FPGA-specific equivalent for pieces represented elsewhere by `regs.h`, `gmac.h`, and PHY MDIO helpers. It integrates with GMAC-style MAC operations, low-level register access, and interrupt demultiplexing for FPGA board variants.

## Risks

The register constants are hardware-specific and not type-checked. A wrong port index in `MAC_REG_ADDR()` can silently target the wrong GMAC block. FPGA and ASIC register maps differ, so using these constants in ASIC paths or vice versa would be a serious integration bug. The many bitfield macros also rely on callers supplying already-range-checked values.

## Test/Build Signals

Build coverage is limited to users compiling against the macro names. Runtime validation would require an FPGA board path: successful interrupt routing, MI0 PHY access, MAC address programming, jumbo/flow-control setup, and traffic through each GMAC port. There is no direct executable code in this header.

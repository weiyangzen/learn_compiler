# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb/regs.h

## Purpose

`regs.h` is the main ASIC register map for the Chelsio T1/T2 cxgb driver. It defines offsets and bitfield helpers for SGE, memory controllers, TPI, transport processor, routing, CSPI/ESPI, ULP, platform interrupt, MC5, and PCI configuration blocks. It is the hardware vocabulary used by the implementation files to program DMA rings, interrupts, offload checksums, MAC interfaces, and diagnostics.

## Important APIs/Data Structures

- SGE register definitions cover `A_SG_CONTROL`, command/free-list/response queue base and size registers, doorbells, response credits, sleeping index, interrupt timer, queue pointers, and SGE interrupt cause/enable bits.
- MC3/MC4 definitions cover memory timing, ECC, BIST, interrupt, and bad-data registers.
- TPI definitions cover address, write/read data, CSR, ready/write bits, and parity settings for external device access.
- TP definitions cover input/output configuration, global settings, memory manager sizes/bases, TCP options, timers, QoS, MTU, reset, MIB, flow control, congestion, and drop counters.
- RAT, CSPI, ESPI, ULP, PL, and MC5 blocks define route tables, SPI calendars/watermarks/status, upper-layer protocol limits/interrupts, platform interrupt cause/enable bits, and TCAM/search engine controls.
- `S_`, `M_`, `V_`, `G_`, and `F_` macros implement the driver-wide shift/mask/encode/decode/flag convention.
- PCI config register offsets such as `A_PCICFG_PM_CSR` are used for software reset and power-management interactions.

## Control Flow

This header contains no runtime control flow. Driver code uses it by composing bitfields with `V_*`/`F_*`, writing registers with `writel()` or TPI helpers, reading status with `readl()`, and decoding fields with `G_*`. For example, `sge.c` programs queue bases and control flags, `espi.c` programs ESPI watermarks and monitor selection, `cxgb2.c` dumps register ranges for ethtool, and `pm3393.c` uses platform interrupt bits.

## Dependencies

`regs.h` is self-contained at the source level but depends conceptually on the T1/T2 ASIC register layout. It is included by most low-level files in this work item. Correct use requires Linux MMIO ordering rules and the adapter's mapped `regs` base.

## Integration Points

- `sge.c` is the heaviest consumer for DMA ring setup, interrupts, coalescing, doorbells, and queue credits.
- `cxgb2.c` uses register ranges for ethtool register dumps and PCI power-management reset.
- `espi.c` uses ESPI, port-config, and platform interrupt definitions.
- `pm3393.c` uses platform interrupt definitions and relies on the same TPI address space model for external device access.
- Other cxgb modules outside this work item use TP, MC, ULP, RAT, and MC5 definitions.

## Risks

The header is large and untyped, so register/block mixups compile cleanly but can break hardware. Field value macros do not range-check inputs. Some register ranges differ by chip generation, but the constants themselves do not encode generation constraints. Etthool register dumps in `cxgb2.c` assume selected ranges are readable and stable.

## Test/Build Signals

Compile-time signals are broad: missing or renamed macros would break many cxgb objects. Runtime signals include successful adapter initialization, DMA operation, interrupt handling, checksum offload, ESPI setup, ethtool register dumps, and absence of fatal SGE/ESPI/MC/TP interrupt reports. There are no direct tests for the header alone.

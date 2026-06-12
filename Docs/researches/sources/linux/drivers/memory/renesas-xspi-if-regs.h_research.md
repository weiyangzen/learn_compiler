# Research: sources/linux/drivers/memory/renesas-xspi-if-regs.h

## Purpose
This header defines the register offsets and bitfield helper macros used by the Renesas RZ xSPI backend in `renesas-rpc-if.c`. It is a hardware-description header only; it contains no executable control flow.

## Important APIs and Data Structures
The exported contract is a set of preprocessor definitions. Register offsets cover wrapper configuration, bridge configuration, command-map configuration, link I/O configuration, bridge-map control, manual command/data buffers, calibration control, and interrupt status/clear/enable registers.

Important bitfield helpers include `XSPI_BMCFG_MWRSIZE()`, `XSPI_CMCFG0_ADDSIZE()`, `XSPI_CMCFG1_RDCMD()`, `XSPI_CMCFG2_WRCMD()`, `XSPI_LIOCFG_PRTMD()`, `XSPI_CDCTL0_TRREQ`, `XSPI_CDTBUF_*`, `XSPI_INTS_CMDCMP`, and `XSPI_INTC_CMDCMPC`. It also defines `MWRSIZE_MAX` and protocol constants for 1S/2S/4S command/address/data modes.

## Control Flow
There is no runtime flow in this header. Consumers compose register values with the macros and pass them to MMIO/regmap operations. The manual-transfer path uses `XSPI_CDTBUF*`, `XSPI_CDABUF0`, and `XSPI_CDD*BUF0`; the direct-map path uses `XSPI_CMCFG*`, `XSPI_BMCTL*`, `XSPI_BMCFG`, and `XSPI_LIOCFGCS0`.

## Dependencies
The header depends only on `<linux/bits.h>` for `BIT()` and `GENMASK()` style bit definitions. It is guarded by `__RENESAS_XSPI_IF_REGS_H__`.

## Integration Points
The direct consumer in this work item is `renesas-rpc-if.c`. The constants are tied to the `renesas,r9a09g047-xspi` implementation path and are used by the shared RPC-IF core to expose xSPI operations through the same public RPC-IF API.

## Risks
Bitfield macros mask inputs but do not validate semantic ranges, so incorrect call-site values can silently truncate. The protocol constants are raw hardware encodings; using zero or a mismatched value changes bus mode programming. `MWRSIZE_MAX` constrains direct-map write chunking and must match hardware bridge expectations.

## Test and Build Signals
Build validation is primarily compile-time: users must include the header without duplicate symbol conflicts and all macros must type-check in register programming expressions. Runtime validation comes indirectly from xSPI probe, manual transfer completion via `XSPI_INTS_CMDCMP`, and direct-map read/write behavior in the Renesas xSPI path.

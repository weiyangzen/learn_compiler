# Research: sources/linux/drivers/net/ethernet/cavium/liquidio/cn68xx_regs.h

## Purpose
This header adds CN68XX-specific LiquidIO register definitions that supplement the shared CN6XXX register map.

## Important APIs/Data Structures
- `CN68XX_SLI_IQ_PORT0_PKIND` and `CN68XX_SLI_IQ_PORT_PKIND(iq)` define packet-kind register addressing for input queues.
- `CN68XX_SLI_TX_PIPE` identifies the transmit pipe register used by CN68XX packet-control setup.
- `CN68XX_INTR_PIPE_ERR` defines a CN68XX pipe error interrupt bit.

## Control Flow
There is no executable control flow. The file is a small macro-only extension for CN68XX hardware.

## Dependencies
- Assumes bit helper macros such as `BIT_ULL` are available from including files.
- Used together with `cn66xx_regs.h`, not as a complete standalone register map.

## Integration Points
- `cn68xx_device.c` uses `CN68XX_SLI_TX_PIPE` to program the number of output queues into the TX pipe register.
- The header provides CN68XX-specific definitions while the implementation reuses common CN6XXX queue, interrupt, and BAR1 macros.

## Risks
- This file is intentionally sparse; using it without the shared CN6XXX register header would leave most required registers undefined.
- The TX pipe field manipulation in the implementation depends on the address and field assumptions behind `CN68XX_SLI_TX_PIPE`.

## Test/Build Signals
- Compile-time coverage comes from `cn68xx_device.c`.
- Runtime validation is indirect through CN68XX packet-control setup, output queue operation, and interrupt behavior.

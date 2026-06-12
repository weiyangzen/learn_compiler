# Research: sources/linux/drivers/hsi/controllers/omap_ssi_regs.h

## Purpose
This header defines register offsets and bit fields for the OMAP SSI SYS, SST, SSR, and GDD hardware blocks used by the OMAP SSI driver.

## Important APIs/Data Structures
- SYS register macros cover revision, sysconfig/status, MPU interrupt status/enable, GDD interrupt status/enable, and wake-line set/clear/status.
- SST macros define TX mode, frame size, state, buffer state, divisor, break, channel count, arbitration, and per-channel buffers.
- SSR macros define RX mode, frame size, state, break, errors, overrun, timeout, channel count, and per-channel buffers.
- GDD macros define DMA global control/reset and per-logical-channel CSDP, CCR, CICR, CSR, source/destination address, frame count, and link registers.
- Bit helpers such as `SSI_DATAACCEPT(channel)`, `SSI_DATAAVAILABLE(channel)`, `SSI_WAKE(channel)`, and `SSI_GDD_LCH(channel)` map logical channels to interrupt/wake bits.

## Control Flow
- Controller init uses GDD reset/control macros.
- Port setup writes SST/SSR mode, frame size, channel count, timeout, arbitration, and divisor registers.
- PIO and DMA paths arm SYS MPU interrupt bits and GDD channel interrupt bits using these definitions.
- IRQ handlers read status bits, service DATAACCEPT/DATAAVAILABLE/BREAK/ERROR conditions, and acknowledge by writing status/ack registers.
- Runtime PM restore writes saved context back through these offsets.

## Dependencies
- Included by `omap_ssi_core.c` and `omap_ssi_port.c`.
- Assumes MMIO accessors use byte offsets for `readl/writel` and 16-bit offsets for `readw/writew` where the GDD register layout requires it.
- The register model is paired with OMAP SSI device-tree resources named `sys`, `gdd`, `tx`, and `rx`.

## Integration Points
- Encodes the hardware contract used by HSI controller callbacks, GDD DMA handling, wake-line control, and debugfs register dumps.
- `SSI_MAX_DIVISOR`, `SSI_CHANNELS_DEFAULT`, and mode constants are consumed by setup and validation paths in the port driver.

## Risks
- Incorrect register width or offset use can corrupt adjacent GDD channel registers.
- Channel-bit macros assume channel IDs are within hardware range; caller validation is required.
- Wake and interrupt status registers use write-to-ack style in several paths, so confusing status and enable macros would break interrupt handling.

## Test/Build Signals
- Build coverage catches missing macro names but not offset correctness.
- Runtime signals include valid debugfs register dumps, successful DMA completion interrupts, correct PIO DATAACCEPT/DATAAVAILABLE servicing, and wake-line event delivery.

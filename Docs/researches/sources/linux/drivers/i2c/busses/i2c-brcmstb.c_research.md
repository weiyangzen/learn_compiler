# Research: sources/linux/drivers/i2c/busses/i2c-brcmstb.c

## Purpose
This driver supports Broadcom set-top, peripheral, and BCM2711 HDMI BSC I2C controllers. It provides chunked register-window transfers, optional interrupt or polling completion, atomic transfers, endian-aware MMIO, and SoC-specific data register sizing.

## Important APIs/Data Structures
- `struct bsc_regs` models the controller register layout and also backs cached register values.
- `struct brcmstb_i2c_dev` stores MMIO base, IRQ, cached register map, adapter, completion, clock frequency, data register size, and atomic flag.
- `brcmstb_i2c_xfer_bsc_data()` performs one controller-sized read/write chunk.
- `brcmstb_i2c_xfer()` handles message iteration, start/stop condition flags, chunking, and address phase.
- `brcmstb_i2c_xfer_atomic()` disables IRQ and uses polling semantics.

## Control Flow
Probe maps registers, optionally releases BCM2711 HDMI BSC ownership from AUTOI2C, reads optional interrupt name and IRQ, disables BSC interrupts, requests IRQ or falls back to polling, reads/chooses clock frequency, chooses one-byte or four-byte data register mode from compatible, writes defaults, and registers the adapter. Transfers set condition flags per message/chunk, program target address unless `I2C_M_NOSTART`, split data to `N_DATA_REGS * data_regsz`, and wait for interrupt or polling completion after each command.

## Dependencies
Depends on OF compatibles `brcm,brcmstb-i2c`, `brcm,brcmper-i2c`, and `brcm,bcm2711-hdmi-i2c`, platform MMIO resources, optional IRQ, I2C core, completions, and PM sleep callbacks.

## Integration Points
Exposes I2C, SMBus emulation, 10-bit addressing, `I2C_FUNC_NOSTART`, and protocol mangling. Suspend/resume marks adapter suspended/resumed and restores BSC defaults. BCM2711 HDMI integration uses a named `auto-i2c` resource to release the BSC block.

## Risks
Clock rates must match the static `bsc_clk` table or the current hardware rate is retained. Chunking and condition flags are subtle for multi-message and long transfers. Polling fallback and atomic mode share paths with IRQ mode, so state flags must be restored. Endian-specific accessors must match CPU/controller expectations.

## Test/Build Signals
Run builds for big- and little-endian configurations if applicable. Runtime tests should cover interrupt and polling mode, 1-byte and 4-byte register sizes, long chunked reads/writes, `I2C_M_NOSTART`, ignore-NACK transfers, atomic transfer path, suspend/resume, and BCM2711 HDMI release.

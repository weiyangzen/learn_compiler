# Research: sources/linux/drivers/i2c/busses/i2c-mxs.c

## Purpose
This file implements the Freescale MXS I2C bus driver for i.MX23 and i.MX28-style controllers. It supports a mix of PIO and DMA transfers, derives timing registers from firmware clock-frequency, handles i.MX23-specific reset quirks, and registers a numbered I2C adapter early in boot.

## Important APIs/Data Structures
- `struct mxs_i2c_dev` stores device type, MMIO registers, command completion, last error, adapter, timing register values, DMA channel, PIO command/data words, scatterlists, and DMA direction state.
- `enum mxs_i2c_devtype` distinguishes i.MX23 (`MXS_I2C_V1`) and i.MX28 (`MXS_I2C_V2`).
- Command macros `MXS_CMD_I2C_SELECT`, `MXS_CMD_I2C_WRITE`, and `MXS_CMD_I2C_READ` compose controller command words from CTRL0 bits.
- `mxs_i2c_algo` implements `.xfer` and `.functionality`; `mxs_i2c_quirks` forbids zero-length transfers.

## Control Flow
Probe identifies the device type from OF data, maps registers, requests the IRQ, reads timing data from `clock-frequency`, requests the shared `rx-tx` DMA channel, resets and programs timing registers, initializes the adapter, and registers it as a numbered adapter. The driver uses `subsys_initcall()` rather than `module_platform_driver()` so it can be available early.

For each message, `mxs_i2c_xfer_msg()` chooses PIO for reads up to four bytes and writes below seven bytes; larger transfers use DMA. PIO reads issue a SELECT command with the address, then a READ command, and fetch up to four bytes from the DATA register. PIO writes pack address and payload bytes into 32-bit words, use clock stretching for longer writes, and wait for each command to finish. DMA reads queue a PIO SELECT, DMA address byte write, PIO READ command, and DMA device-to-memory descriptor; DMA writes queue a PIO WRITE command and a two-entry memory-to-device scatterlist containing address plus payload.

Completion is signaled either by DMA callback or by polling in PIO helpers. The IRQ handler records NACK, early termination, master loss, and slave-related error bits into `cmd_err` and clears status. On NACK, the controller is told to clear the halted NAK state. On timeout or non-NACK PIO errors, the block is reset.

## Dependencies
- Linux platform, OF, IRQ, completion, DMA engine, MXS DMA flags, DMA mapping, STMP reset helper, MMIO, and I2C APIs.
- Device tree compatibles `fsl,imx23-i2c` and `fsl,imx28-i2c`.
- A DMA channel named `rx-tx` and a 24 MHz I2C block clock assumption for timing derivation.

## Integration Points
- Registers a numbered I2C adapter with OF child discovery and no-zero-length quirk.
- Uses DMA engine APIs for larger transfers and I2C core DMA-safe message buffer helpers for caller buffers.
- Firmware `clock-frequency` controls derived timing registers; defaults to 100 kHz.
- Removal deletes the adapter, releases DMA, and asserts controller soft reset.

## Risks
- i.MX23 requires reset after every transfer to avoid documented misbehavior; missing that reset can corrupt later bus traffic.
- PIO read is limited to four bytes by FIFO/data-register constraints and enforced with `BUG_ON()`.
- DMA setup has multiple descriptor stages and manual unmap paths; descriptor preparation failures must unwind exactly.
- IRQ status is used for both PIO error polling and DMA error recording, so stale status must be cleared around PIO operations.
- Timing derivation clamps too-fast and too-slow requests, which may silently run a different speed than firmware requested apart from warnings.

## Test/Build Signals
- Builds as GPL platform driver alias `mxs-i2c` registered via `subsys_initcall`.
- Probe errors include MMIO/IRQ/DMA failures, reset failure, and adapter registration failure.
- Runtime signals include debug messages for failed SELECT/READ/WRITE PIO commands, timeout, NACK, and timing clamp warnings.
- Tests should cover i.MX23 and i.MX28 modes, PIO read/write thresholds, DMA read/write, NACK clear behavior, timeout reset, clock-frequency derivation, and zero-length rejection.

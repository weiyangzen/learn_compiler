# Research: sources/linux/drivers/media/rc/nuvoton-cir.h

## Purpose
This header defines the private constants and state used by the Nuvoton CIR driver for w83667hg/w83677hg-style Super I/O consumer infrared hardware. It is not a standalone driver; it centralizes register offsets, bit definitions, chip IDs, debug helpers, FIFO encoding constants, and the `struct nvt_dev` runtime state consumed by the corresponding implementation file.

## Important APIs/data structures
`struct nvt_chip` maps a human-readable chip name to an `enum nvt_chip_ver` hardware ID. `struct nvt_dev` is the main device state: it owns the `rc_dev`, a spinlock, the small RX buffer, Super I/O config register addresses, CIR and wake I/O bases, IRQ number, chip identity fields, and the active carrier setting. The header also defines `nvt_dbg`, `nvt_dbg_verbose`, and `nvt_dbg_wake`, all controlled by the file-scope `debug` parameter.

The register definitions cover normal CIR registers (`CIR_IRCON`, `CIR_IRSTS`, `CIR_SRXFIFO`, transmit FIFO registers, FIFO control bits) and wake-up CIR registers (`CIR_WAKE_*`). Buffer constants such as `BUF_PULSE_BIT`, `BUF_LEN_MASK`, and repeat encodings describe how hardware FIFO bytes encode pulse/space durations.

## Control flow
The header itself has no executable control flow beyond debug macros. It shapes driver control flow by naming hardware events and configuration bits: receive paths test FIFO status and interrupt bits, transmit paths program FIFO and carrier registers, and wake paths configure the separate wake CIR block. Fixed choices such as `CIR_IRCON_SAMPLE_PERIOD_SEL_50`, `CIR_FIFOCON_TX_TRIGGER_LEV_16`, and `CIR_FIFOCON_RX_TRIGGER_LEV_24` imply the implementation uses compile-time sampling and FIFO thresholds rather than runtime policy.

## Dependencies
The header depends on Linux spinlocks and ioctl definitions, plus `rc_dev` and IR timing constants from the media RC subsystem through its implementation context. It assumes low-level port I/O register access in the `.c` file and uses kernel logging through `printk`, `KBUILD_MODNAME`, and loglevel constants.

## Integration points
The key integration point is `struct nvt_dev.rdev`, which binds this hardware-specific state into rc-core. The register and bit definitions are also integration contracts with the Nuvoton Super I/O configuration space, normal CIR block, and wake CIR block. Wake support likely integrates with rc-core scancode wake filters and system power management through the wake register definitions.

## Risks
The debug macros depend on a file-scope `static int debug` in a header, so including this header from multiple C files would create separate debug variables; it is safest when included only by the driver implementation. Many sampling and FIFO threshold choices are hard-coded with FIXME comments, limiting runtime tuning. Register definitions are numerous and low-level, so incorrect offsets or bit masks could produce silent hardware misconfiguration.

## Test/build signals
Build coverage comes through the Nuvoton CIR implementation that includes this header, not through this file alone. Useful signals are successful compilation of the Nuvoton driver, probe on supported chip IDs, IRQ receive tests, transmit carrier programming tests, and suspend/wake tests that exercise `CIR_WAKE_*` register programming.

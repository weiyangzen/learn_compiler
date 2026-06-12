# Research: sources/linux/arch/arm/mach-sa1100/ssp.c

## Purpose
This file provides a generic PIO-style SSP core for SA11x0 systems. It exposes basic word read/write, FIFO flush, enable/disable, state save/restore, and resource lifecycle helpers around the SA1100 serial port 4 SSP block.

## Important APIs/Data Structures
Important exported functions are `ssp_write_word()`, `ssp_read_word()`, `ssp_flush()`, `ssp_enable()`, `ssp_disable()`, `ssp_save_state()`, `ssp_restore_state()`, `ssp_init()`, and `ssp_exit()`. The `ssp_interrupt()` handler only acknowledges receiver overrun and warns, leaving higher-level transaction policy to callers.

## Control Flow
`ssp_init()` validates that the port is available, claims the SSP register region, clears overrun state, and requests the IRQ. Normal data flow is synchronous polling: `ssp_write_word()` waits for TX FIFO space then for busy state, `ssp_read_word()` waits for RX data, and `ssp_flush()` drains RX while waiting for the engine to go idle.

## Dependencies
The driver depends on SA1100 register definitions, `IRQ_Ser4SSP`, the platform memory region model, and the `struct ssp_state` definition from `asm/hardware/ssp.h`. It is intentionally low-level and expects callers to provide locking and transaction framing.

## Integration Points
In this subset the main consumer is `jornada720_ssp.c`, which layers MCU-specific protocol handling over these primitives. Suspend/resume aware users can also consume the save/restore helpers to keep SSP configuration stable across low-power events.

## Risks
The interface is intentionally thin and poll-based, so callers can deadlock or spin if the hardware or wiring is wrong. The code also notes that `ssp_read_word()` can wait forever if data never arrives, which makes higher-level timeout policy essential.

## Test/Build Signals
Build success requires the IRQ, MMIO, and exported symbol plumbing to resolve. Runtime signals include clean SSP probe, working read/write cycles, absence of receiver-overrun spam, and successful protocol-level exchanges in consumers like Jornada support.

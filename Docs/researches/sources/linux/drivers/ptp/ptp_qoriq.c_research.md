# Research: sources/linux/drivers/ptp/ptp_qoriq.c

## Purpose

This file implements the Freescale/NXP QorIQ 1588 timer as a PTP hardware clock. It provides common exported operations for QorIQ-style timer users plus a platform driver for device-tree compatible timer blocks.

## Important APIs/Data Structures

- The private state is `struct ptp_qoriq`, defined in `linux/fsl/ptp_qoriq.h` and populated here with register pointers, endianness accessors, timer constants, IRQ, lock, PHC, and feature flags.
- `ptp_qoriq_caps` defines the default PHC operations, two external timestamp channels, PPS support, and no programmable pins.
- Exported functions include `ptp_qoriq_isr()`, `ptp_qoriq_adjfine()`, `ptp_qoriq_adjtime()`, `ptp_qoriq_gettime()`, `ptp_qoriq_settime()`, `ptp_qoriq_enable()`, `ptp_qoriq_init()`, `ptp_qoriq_free()`, and `extts_clean_up()`.
- Register helpers handle counter, offset, alarm, and fixed-period interval register programming.

## Control Flow

- Platform probe allocates `struct ptp_qoriq`, obtains the IRQ and memory resource, claims and maps registers, requests the shared IRQ, then calls `ptp_qoriq_init()`.
- Initialization reads device-tree properties for clock select, timer period, prescaler, addend, FIPER periods, max adjustment, FIFO support, and endianness. Missing timing properties trigger automatic configuration based on the reference clock.
- The timer is initialized to current real time, control/addend/prescaler/FIPER/alarm registers are programmed, the timer is enabled, and the PTP clock is registered.
- `adjfine()` adjusts the addend register from scaled ppm; `adjtime()` updates either the counter or offset depending on eTSEC behavior; `settime()` resets offset and counter.
- `enable()` toggles interrupt masks for external timestamp channels or PPS, cleaning stale ETTS data before enabling external timestamp capture.
- The ISR checks event and mask registers, drains external timestamp registers, emits PPS events, acknowledges handled bits, and returns IRQ status.
- Remove calls `ptp_qoriq_free()`, releases the resource, and frees state.

## Dependencies

- QorIQ register definitions and constants from `linux/fsl/ptp_qoriq.h`.
- OF/platform device infrastructure, memory resources, IRQs, `request_resource()`, and `ioremap()`.
- Clock framework for automatic timer configuration.
- PTP core event and clock registration APIs.
- Endianness-specific register accessors selected by the `little-endian` device-tree property.

## Integration Points

- Platform compatible strings include `fsl,etsec-ptp` and `fsl,fman-ptp-timer`; additional logic recognizes DPAA2 and ENETC-compatible nodes for FIPER3 support.
- Other QorIQ-related drivers can use the exported init/free/operation helpers instead of the platform driver path.
- Device-tree timing properties define the hardware rate model; automatic configuration is a fallback when properties are missing.
- PPS and EXTTS events feed the generic PTP event queues consumed through the PTP char device and sysfs.

## Risks

- Automatic configuration requires a valid reference clock above 100 MHz and a nominal frequency that divides 1000 MHz; invalid clocks prevent probe.
- eTSEC hardware differs by ignoring `TMR_OFF`, so adjustment writes the counter directly on that path.
- External timestamp FIFO support changes cleanup behavior; stale ETTS registers must be drained before enabling events.
- Shared IRQ handling reads event/mask under lock but performs some cleanup outside that lock; register access ordering must remain safe.
- Device-tree property omissions can silently switch to automatic configuration, which may not match board-specific timing expectations.

## Test/Build Signals

- Build signal: requires the QorIQ PTP public header, OF, clock, platform, IRQ, and PTP core support.
- Probe signal: compatible device-tree nodes with an IRQ and memory resource should register `qoriq ptp clock`.
- Runtime signal: PHC get/set/adjfine/adjtime should update counter, offset, addend, alarm, and FIPER state.
- Event signal: enabling EXTTS index 0/1 or PPS should produce `PTP_CLOCK_EXTTS` and `PTP_CLOCK_PPS` events from interrupts.
- Configuration signal: logs about missing required device-tree elements indicate automatic timer configuration was used.

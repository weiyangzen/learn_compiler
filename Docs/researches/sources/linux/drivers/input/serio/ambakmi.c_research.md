# Research: sources/linux/drivers/input/serio/ambakmi.c

## Purpose
Implements an AMBA PL050 KMI keyboard/mouse interface driver. It exposes the AMBA KMI hardware as a `SERIO_8042` port for PS/2 input devices.

## Important APIs/Data Structures
`struct amba_kmi_port` stores the serio port, reference clock, MMIO base, IRQ, divisor, and open state. Main callbacks are `amba_kmi_write()`, `amba_kmi_open()`, `amba_kmi_close()`, interrupt handler `amba_kmi_int()`, and AMBA probe/remove methods.

## Control Flow
Probe requests AMBA regions, allocates private and serio structures, maps MMIO, gets `KMIREFCLK`, records the IRQ, registers the serio port, and stores driver data. Open enables the clock, programs the clock divisor, enables the controller, requests the IRQ, and enables RX interrupts. The IRQ handler drains RX interrupts and forwards data from `KMIDATA`. Write waits for TX empty with a bounded delay before writing a byte. Close disables the controller, frees IRQ, and disables the clock. Resume asks serio to reconnect.

## Dependencies
Depends on AMBA bus APIs, AMBA KMI register definitions, clock APIs, MMIO accessors, IRQ handling, and the serio core. Build inclusion is controlled by `CONFIG_SERIO_AMBAKMI`.

## Integration Points
The AMBA ID table matches PL050-like devices (`0x00041050` masked by `0x000fffff`). Registered serio ports let higher-level PS/2 drivers bind without AMBA awareness.

## Risks
Probe uses manual allocation and cleanup, so every failure path must release regions, mappings, and allocated memory. Open-time IRQ request means interrupt availability is tied to serio consumer open/close. Clock divisor assumes an 8 MHz target from the KMI reference clock.

## Test/Build Signals
Build signals include `module_amba_driver(ambakmi_driver)` and the AMBA device table. Runtime tests should cover probe/remove cleanup, clock enable failure, IRQ request failure, TX timeout, RX interrupt draining, and resume-triggered `serio_reconnect()`.

# Research: sources/linux/drivers/usb/mtu3/mtu3_hw_regs.h

## Purpose
This header defines MTU3 hardware register offsets and bit fields for device, endpoint, QMU, USB2, USB3, and IP power/clock control blocks.

## Important APIs and Data Structures
The file is macro-only. It defines base offsets such as `SSUSB_DEV_BASE`, endpoint CSR offsets, QMU interrupt/status fields, USB3 LTSSM controls, USB2 power-management fields, and IPPC power/port/reset fields. Helper macros extract endpoint counts, speed, trunk version, and port counts from capability registers.

## Control Flow
Implementation files use these definitions with `mtu3_readl()`, `mtu3_writel()`, `mtu3_setbits()`, and `mtu3_clrbits()` to configure clocks, resets, ports, link state, endpoints, QMU queues, interrupts, and device mode.

## Dependencies
The header depends on standard kernel bit macros such as `BIT()` and `GENMASK()` through includers. It has no runtime dependencies of its own.

## Integration Points
`mtu3_core.c` uses the device, endpoint, QMU, link, and power fields. `mtu3_host.c` uses IPPC xHCI/port/power fields. `mtu3_dr.c` uses port role and IDDIG force fields. `mtu3_debugfs.c` exposes many of these registers through debugfs.

## Risks
These constants are the hardware contract. Incorrect masks or offsets can break power sequencing, role switching, endpoint DMA, interrupt acknowledgement, or link state handling. Write-one-to-clear fields require careful masking in callers.

## Test and Build Signals
Build success verifies macro availability to all MTU3 files. Runtime validation comes from stable clocks, detected endpoint/port counts, correct link-speed interrupts, working QMU transfers, and debugfs register dumps matching expected hardware state.

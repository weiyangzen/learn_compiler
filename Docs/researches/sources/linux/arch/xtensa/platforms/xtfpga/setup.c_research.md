# Research: sources/linux/arch/xtensa/platforms/xtfpga/setup.c

## Purpose
This file is the board setup layer for Xtensa XTFPGA platforms. It wires reboot and power-off behavior, clock discovery, MAC address adjustment, and either device-tree-based or legacy platform-device registration.

## Important APIs/Data Structures
- `xtfpga_power_off()` writes `POWEROFF` to the LCD, disables interrupts, and spins forever.
- `xtfpga_restart()` first writes `0xdead` to `XTFPGA_SWRST_VADDR`, then falls back to `cpu_reset()`.
- `platform_calibrate_ccount()` loads `ccount_freq` from `XTFPGA_CLKFRQ_VADDR` when `CONFIG_XTENSA_CALIBRATE_CCOUNT` is enabled.
- `xtfpga_clk_setup()` and `CLK_OF_DECLARE(...)` expose the board clock as a fixed-rate OF clock provider.
- `update_local_mac()` clones the `local-mac-address` property and rewrites the low byte from `DIP_SWITCHES_VADDR`.
- In the non-OF path, static `resource`, `platform_device`, `ethoc_platform_data`, `c67x00_platform_data`, and `plat_serial8250_port` tables describe Ethernet, USB, and UART devices.

## Control Flow
The file is split by `CONFIG_USE_OF`. In the OF path, `machine_setup()` updates the OpenCores Ethernet MAC node if present, registers sys-off handlers, and runs as an `arch_initcall`. In the non-OF path, `xtavnet_init()` derives the MAC and UART clock from board registers, registers three platform devices, logs the MAC, and then installs the same sys-off handlers.

## Dependencies
Dependencies include Linux OF, clock-provider, reboot, platform device, serial8250, USB `c67x00`, and `ethoc` support, plus Xtensa CPU helpers and XTFPGA hardware address macros from `platform/hardware.h`.

## Integration Points
This file connects low-level FPGA registers to generic kernel subsystems: sys-off callbacks, OF clock consumers, the Ethernet MAC driver, the USB host/device driver, and the 8250 serial layer. It also reuses [`lcd.c`](./lcd.c_research.md) for visible power-off feedback.

## Risks
All hardware access is direct MMIO with almost no error recovery. Power-off is not a real shutdown path; it is an infinite idle loop. The OF and non-OF branches can drift behaviorally over time, especially around MAC handling, device registration, and handler ordering.

## Test/Build Signals
`CLK_OF_DECLARE`, `arch_initcall(machine_setup)`, and `arch_initcall(xtavnet_init)` are strong build-time signals of boot-path integration. Runtime validation comes from successful reboot/power-off handling, correct clock registration, correct MAC rewriting from the DIP switches, and the presence of Ethernet/USB/UART devices in the booted kernel.

# Research: sources/linux/arch/mips/jazz/setup.c

## Purpose
Performs Jazz platform memory and device setup, including fixed TLB MMIO mappings, I/O resource reservation, preferred console selection, restart hook registration, and platform-device creation for built-in peripherals.

## Important APIs/Data Structures
Important functions and objects are `plat_mem_setup`, `jazz_setup_devinit`, the `jazz_io_resources` array, serial `plat_serial8250_port` data, and the platform devices for serial, ESP SCSI, SONIC Ethernet, RTC CMOS, and PC speaker.

## Control Flow
Early memory setup installs wired TLB mappings, configures the port base and optional EISA flag, reserves standard PC-style I/O ranges, installs `jazz_machine_restart`, and selects `ttyS0` as the preferred console. Later a `device_initcall` registers platform devices describing onboard peripherals and their MMIO/IRQ resources.

## Dependencies
Depends on the resource, platform-device, serial 8250, DMA-mapping, and TLB helper frameworks plus Jazz address/IRQ definitions and the reset implementation.

## Integration Points
Bridges generic subsystems to the Jazz board by describing fixed hardware resources in a way standard drivers can consume. It also integrates with reboot and console infrastructure very early in boot.

## Risks
The fixed MMIO and IRQ resource descriptions are platform-critical. Mistakes in wired mappings, UART clock assumptions, or resource ranges can break console, SCSI, networking, or reboot before debugging facilities are available.

## Test/Build Signals
Build signal is registration of the device-initcall and successful linking of referenced platform subsystems. Runtime signals are early serial console output and successful probing of the registered onboard devices.

# Research: sources/linux/arch/sh/boards/mach-sh7763rdp/setup.c

## Purpose
RDP support code for the SH7763 evaluation board at `sources/linux/arch/sh/boards/mach-sh7763rdp/setup.c`, covering early board registration and interrupt plumbing.

## Important APIs/Data Structures
- Functions or entry points: `sh7763rdp_devices_setup`, `sh7763rdp_setup`.
- Data structures: `mtd_partition`, `physmap_flash_data`, `resource`, `platform_device`, `sh_eth_plat_data`, `fb_videomode`, `sh7760fb_platdata`, `sh_machine_vector`.

## Control Flow
Initialization is anchored by initcall hooks such as `sh7763rdp_devices_setup`. Within the file, the main callable steps revolve around `sh7763rdp_devices_setup`, `sh7763rdp_setup`, with early setup registering devices, IRQ paths, or helper tables before generic subsystems probe.

## Dependencies
- Included headers: `<linux/init.h>`, `<linux/platform_device.h>`, `<linux/interrupt.h>`, `<linux/input.h>`, `<linux/mtd/physmap.h>`, `<linux/fb.h>`, `<linux/io.h>`, `<linux/sh_eth.h>`, ....
- Observed subsystem dependencies: `MMIO register access`, `IRQ core APIs`, `platform-device registration`.

## Integration Points
- Hooks the SH7763 RDP board into generic SH interrupt and platform-device registration paths.
- Call-level integration is visible through symbols such as `sh7763rdp_devices_setup`, `sh7763rdp_setup`.

## Risks
- Direct register programming makes ordering, address constants, and bit definitions critical; a single wrong value can break board bring-up or hang the bus.
- IRQ setup bugs tend to manifest as lost interrupts, interrupt storms, or wakeup failures, and they are hard to isolate once the wrong mapping is installed.

## Test/Build Signals
- Initcall presence (`sh7763rdp_devices_setup`) means boot logs and successful subsystem registration are the first runtime checks.
- The source emits `printk`/`pr_*` diagnostics, so boot logs can confirm whether its setup path ran and whether controller state looked sane.

# Research: sources/linux/drivers/usb/host/sl811_cs.c

## Purpose
`sl811_cs.c` is the PCMCIA/CardBus glue driver for SL811HS hardware found in the RATOC/REX-CFU1U USB host CompactFlash card. It claims a PCMCIA function, validates its I/O and IRQ resources, then creates a `sl811-hcd` platform device so the main SL811 HCD can bind to it.

## Important APIs and Data Structures
- `struct local_info_t` stores the associated `struct pcmcia_device`.
- Static `platform_data` supplies SL811 power timing and budget defaults.
- Static `resources[]` exposes one IRQ resource and two adjacent I/O resources for address and data registers.
- Static `platform_dev` is a singleton platform device whose name is copied from exported `sl811h_driver.driver.name`.
- `sl811_hc_init()` populates resources and registers the platform device.
- `sl811_cs_config_check()`, `sl811_cs_config()`, `sl811_cs_probe()`, `sl811_cs_detach()`, and `sl811_cs_release()` implement PCMCIA lifecycle.
- `sl811_ids` matches `PCMCIA_DEVICE_MANF_CARD(0xc015, 0x0001)`.

## Control Flow
When a matching PCMCIA device appears, `sl811_cs_probe()` allocates local private data and calls `sl811_cs_config()`. Configuration enables IRQ, VPP/VCC checks, and automatic I/O assignment, loops through possible PCMCIA configurations, requires at least two I/O bytes and an IRQ, enables the device, then calls `sl811_hc_init()` with the base I/O address and IRQ. `sl811_hc_init()` rejects concurrent use of the singleton platform device, sets parent and resources, assigns the platform device name from `sl811h_driver`, and registers it. Detach calls release, disables the PCMCIA function, unregisters the platform device, and frees private data.

## Dependencies
This file depends on the PCMCIA core, platform-device core, `linux/usb/sl811.h` platform data, and the exported `struct platform_driver sl811h_driver` from `sl811-hcd.c`. The explicit external symbol creates a link/load-order dependency so the HCD driver is initialized before the shim registers its platform device.

## Integration Points
The output of this driver is a platform device that the `sl811-hcd` platform driver probes. The platform resources map PCMCIA I/O byte 0 as the SL811 address register and byte 1 as the data register. Device removal reverses both PCMCIA enablement and platform-device registration.

## Risks
The platform device and resources are static singletons, so only one card can be active. The release path always unregisters `platform_dev`, which depends on registration state matching PCMCIA state. The platform reset hook is a FIXME, so robust card-level reset depends on generic SL811 register reset behavior. Configuration failure funnels through a shared `failed` label and can call release after partially completed PCMCIA setup, so ordering matters.

## Test and Build Signals
Build requires PCMCIA support and visibility of `sl811h_driver`. Runtime success is indicated by PCMCIA matching the RATOC card, `pcmcia_enable_device()` succeeding, platform registration of `sl811-hcd`, and subsequent SL811 HCD probe. Failure signals include "sl811_cs_config failed", missing IRQ, or an I/O window smaller than two bytes.

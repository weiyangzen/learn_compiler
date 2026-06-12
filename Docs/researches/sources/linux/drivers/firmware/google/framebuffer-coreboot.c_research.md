# Research: sources/linux/drivers/firmware/google/framebuffer-coreboot.c

## Purpose
Registers a framebuffer described by a coreboot table entry as a platform framebuffer device when Linux did not already receive usable `screen_info`.

## Important APIs/data structures
Consumes `struct lb_framebuffer` from `coreboot_device`. Uses a memory resource for framebuffer storage, optional PCI parent discovery, and either `coreboot-framebuffer` platform data or deprecated `simple-framebuffer` data.

## Control flow
Probe ignores the entry if sysfb already handles screen info or the physical address is zero. It builds a framebuffer memory resource, finds an enabled PCI display parent if possible, selects a DRM coreboot framebuffer path when configured, otherwise maps bit masks to `SIMPLEFB_FORMATS`, then registers the platform device.

## Dependencies
Depends on the coreboot bus, sysfb, platform device registration, PCI helpers when enabled, and optional DRM coreboot framebuffer support.

## Integration points
Binds to `CB_TAG_FRAMEBUFFER` devices from `coreboot_table.c`. Provides framebuffer handoff to `coreboot-framebuffer` or `simple-framebuffer` drivers.

## Risks
Resource size is derived from firmware-reported resolution and stride. Incorrect format masks or disabled PCI BARs prevent registration. Parent device references must be released after platform-device creation.

## Test/build signals
Built with `CONFIG_GOOGLE_FRAMEBUFFER_COREBOOT`. Runtime signals include a registered framebuffer platform device and absence of duplicate sysfb ownership.

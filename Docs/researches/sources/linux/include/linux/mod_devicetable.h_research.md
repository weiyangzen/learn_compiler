# Research: sources/linux/include/linux/mod_devicetable.h

## Purpose
`mod_devicetable.h` defines the device ID table formats consumed by drivers, bus match code, and module alias generation.

## Important APIs/Data Structures
It declares `kernel_ulong_t` and many match-table structs: PCI, IEEE1394, USB, HID, CCW/AP/CSS, ACPI, PNP, serio, HDA, SoundWire, OF, VIO, PCMCIA, input, EISA, parisc, SDIO, SSB, BCMA, virtio, Hyper-V, rpmsg, I2C, PCI endpoint function, I3C, SPI, SlimBus, APR, SPMI, DMI, platform, MDIO, Zorro, ISA PNP, AMBA, MIPS CDMM, x86 CPU, IPACK, MEI, RapidIO, auxiliary, SSAM, type-C, TB service, and several sensor/firmware buses. It also defines per-bus wildcard constants, match flags, name sizes, and modalias formats.

## Control Flow
Drivers place arrays of these structs in module device tables. Bus match code compares device attributes against the relevant table fields and match flags. Build-time `file2alias` tooling parses the same binary table layout to generate modalias strings for automatic module loading.

## Dependencies
It depends on MEI constants, fixed-width kernel types, and UUID/GUID definitions. Many structs mirror UAPI, firmware, or bus-specific ABI expectations even though this header is internal.

## Integration Points
Included by driver headers and used by `MODULE_DEVICE_TABLE()` in `module.h`, bus core matching, depmod/modprobe alias generation, and userspace hotplug autoloading.

## Risks
Struct layout is ABI-like for module tooling; changing field order or sizes can silently break alias generation. Wrong match flags or wildcards compile but prevent driver binding or cause overbroad matches.

## Test/Build Signals
Build signals include `modpost`/`file2alias` success and driver table compilation. Runtime signals include modalias strings in sysfs, udev autoloading, and expected bus probe matching.

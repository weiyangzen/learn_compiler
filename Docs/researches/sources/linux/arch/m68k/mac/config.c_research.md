# Research: sources/linux/arch/m68k/mac/config.c

## Purpose
This file is the central Macintosh platform configuration layer for m68k Linux. It parses Mac-specific boot records, selects a machine profile, installs machine callbacks, initializes low-level controller subsystems, and registers model-dependent platform devices.

## Important APIs/Data Structures
Core data structures are `struct mac_booter_data mac_bi_data`, the exported `struct mac_model *macintosh_config`, the large `mac_data_table[]` model database, and the exported serial `platform_device` instances `scc_a_pdev` and `scc_b_pdev`. Important entry points are `mac_parse_bootinfo()`, `config_mac()`, `mac_identify()`, `mac_report_hardware()`, `mac_get_model()`, and the `arch_initcall`-registered `mac_platform_init()`.

## Control Flow
Boot flow starts with `mac_parse_bootinfo()`, which consumes tagged big-endian boot records and fills `mac_bi_data`. `config_mac()` then installs machine hooks such as `mach_init_IRQ`, `mach_hwclk`, `mach_reset`, `mach_halt`, and optionally `mach_beep`, calls `mac_identify()` to choose a `mac_model`, logs hardware, and installs special behaviors like IIci cache flushing. `mac_identify()` matches the boot-time model id against `mac_data_table`, configures SCC resources and IRQs, logs booter state, and invokes subsystem probes in a fixed order: `iop_init()`, `oss_init()`, `via_init()`, `psc_init()`, `baboon_init()`, then optional CUDA/PMU discovery. Later, `mac_platform_init()` registers serial devices and conditionally instantiates floppy, SCSI, IDE, and Ethernet platform devices based on fields in `macintosh_config`.

## Dependencies
The file depends on many architecture and driver interfaces: bootinfo tags, `machdep` callback slots, platform-device helpers, ATA and RTC APIs, ADB/CUDA/PMU support, and Mac-specific controller headers for VIA, OSS, PSC, and IOP. It also depends on the accuracy of hardcoded addresses and IRQ constants associated with each model family.

## Integration Points
This file is the bridge between firmware/booter metadata and all other Mac support files. `misc.c`, `macints.c`, `via.c`, `oss.c`, `psc.c`, `iop.c`, `baboon.c`, and `macboing.c` all key behavior off `macintosh_config`. It also publishes platform devices consumed by serial, SCSI, floppy, IDE, and Ethernet drivers elsewhere in the kernel.

## Risks
The model table contains explicit comments noting guesswork and fragile assumptions. A misclassified machine can send control flow down the wrong VIA/OSS/PSC/ADB path and fail early, especially during interrupt or RTC setup. The platform-device section hardcodes MMIO windows and IRQ lines, so regressions there would surface as broken peripheral enumeration. Because `obj-y` always includes this file, mistakes affect every m68k Macintosh build.

## Test/Build Signals
Build signals include successful linkage of exported symbols like `macintosh_config`, `scc_a_pdev`, and `scc_b_pdev`, plus registration of the `arch_initcall`. Runtime signals are early boot logs showing model detection, bootinfo dumps, controller detection, and correct platform device creation for serial, storage, and network devices on different Mac families.

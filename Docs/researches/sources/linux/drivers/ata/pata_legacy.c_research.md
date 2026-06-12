# Research: sources/linux/drivers/ata/pata_legacy.c

## Purpose
- Probes and exposes legacy ISA-side ATA ports on PC-class systems, including classic primary/secondary ports and optional tertiary/quaternary legacy addresses.
- Preserves BIOS- or snoop-configured timing rather than trying to tune truly old controllers through modern PCI logic.

## Important APIs and Data Structures
- Module parameters `all`, `probe_all`, `probe_mask`, `autospeed`, `pio_mask`, and `iordy_mask` control which ports are probed and how permissive the driver is.
- `struct legacy_probe` describes a candidate port/IRQ/type slot; `struct legacy_data` stores per-slot runtime state and the synthetic `platform_device`.
- `controllers[]` selects between `legacy_port_ops` (BIOS-preserved timing via `legacy_set_mode()`) and `simple_port_ops` (hardware snoops commands and changes speed itself).
- Arrays `probe_list`, `legacy_data`, and `legacy_host` implement a fixed six-slot probing and lifetime model.

## Control Flow
- Module init enters `legacy_init()`, scans PCI devices to suppress overlapping legacy probes, applies special-case filtering for bridge-integrated ATA cells, and seeds the probe list with candidate legacy addresses according to module parameters.
- `probe_chip_type()` derives whether a candidate port is BIOS-timed or snooping hardware based on `autospeed`.
- `legacy_init_one()` synthesizes a `platform_device`, reserves the legacy IO regions, maps them, allocates a one-port libata host, applies port flags and control ops, activates the host, and only keeps it if libata actually found a device.
- `legacy_set_mode()` intentionally refuses tuning and forces libata’s notion of each enabled device to PIO mode, preserving whatever the BIOS or external chipset logic already chose.
- Exit walks the fixed slot arrays, detaches any active host, and unregisters the companion platform device.

## Dependencies
- Depends on legacy IO-port reservation/mapping, platform-device helpers, PCI enumeration for overlap detection, and libata SFF support.
- Does not rely on PCI BAR IDE mappings; instead it uses hard-coded legacy port addresses like `0x1f0/0x3f6`.

## Integration Points
- Integrates with libata via `ATA_PIO_SHT(DRV_NAME)`, `ata_host_alloc()`, `ata_sff_std_ports()`, and `ata_host_activate()`.
- Integrates with PCI discovery only as a filter to avoid colliding with native or bridge-integrated ATA implementations.
- Exposes discovered legacy ports as synthetic platform devices so managed resource helpers can be used cleanly.

## Risks
- This file intentionally operates in a heuristic space: probing legacy addresses can collide with other hardware if overlap detection or module-parameter selection is wrong.
- Timing is mostly trusted from firmware or hardware snooping, so performance and correctness depend on preexisting platform setup rather than active driver programming.
- The fixed six-slot model and post-probe “detach if empty” flow are simple but can hide partially described hardware if detection is flaky.

## Test/Build Signals
- Build coverage should include both init/exit paths and the module-parameter plumbing.
- Runtime signals are successful reservation of legacy IO ranges, correct suppression when PCI ownership is detected, and host retention only after device discovery.
- There are no automated tests; practical validation requires booting on systems with real legacy decoding or emulated legacy IDE hardware.

# Research: sources/linux/drivers/hwmon/lenovo-ec-sensors.c

## Purpose
`lenovo-ec-sensors.c` exposes embedded-controller temperature and fan sensors on selected Lenovo ThinkStation workstations. It reads Microchip EC EMI registers through fixed I/O ports and maps raw channels to model-specific labels.

## Important APIs and Data Structures
- EC EMI I/O registers span `0x0900..0x090c`, with application ID, EC address, and four data-byte registers.
- `get_ec_reg()` selects application ID, writes a page/index-derived address, reads one data byte, and clears by writing application ID again.
- `enum systems` identifies PX, P7, P5, and P8 workstation layouts.
- Per-system arrays map visible hwmon channels to EC temperature/fan indices and labels.
- `struct ec_sensors_data` stores the mutex, selected fan/temp labels, and selected fan/temp maps.
- Static hwmon channel-info arrays define the exact channel counts for PX, P8, P7, and P5.

## Control Flow
Module init DMI-checks supported ThinkStation product names and creates a platform bundle. Probe allocates state, requests the fixed I/O region, initializes EC access state, verifies the EC signature bytes are `MCHP`, selects the matching DMI entry, assigns model-specific labels/maps/channel info into the global `lenovo_ec_chip_info`, and registers hwmon.

Temperature reads use the selected temp map, read page 2 offset `0x81 + channel`, return `-ENODATA` for raw values `<= 0x40`, and otherwise report `(raw - 0x40) * 1000`. Fan reads use the selected fan map, read low/high bytes from page 4 offsets `0x20/0x21 + 2*channel` for current RPM or `0x40/0x41 + 2*channel` for max RPM. All EC byte sequences are guarded by `mec_mutex`.

## Dependencies
- DMI, platform bundle creation, fixed I/O port access, mutexes, and hwmon.
- Supported systems are identified only by Lenovo vendor and product-name DMI strings.

## Integration Points
- Platform driver name is `lenovo-ec-sensors`; hwmon name is `lenovo_ec`.
- DMI product names map to sensor tables: PX (`30EU`, `30EV`), P7 (`30F2`, `30F3`), P5 (`30G9`, `30GA`), and P8 (`30HH`, `30HJ`).
- Exposes read-only temp input/label and fan input/max/label attributes.

## Risks
- `lenovo_ec_chip_info.info` is a global mutable field changed per probe; this is acceptable for the bundled single device but would be fragile for multiple instances.
- Probe uses `request_region()` manually and relies on exit/error paths for release.
- The EC signature check uses logical AND between byte mismatches, so a partial signature match can pass.
- Fixed I/O ports and register maps are system-specific; unsupported DMI systems are rejected.
- Temperature raw values at or below `0x40` are treated as no data, which may suppress low readings by design.

## Test and Build Signals
- Build requires DMI, platform, IO port, mutex, and hwmon support.
- Runtime tests should validate every DMI table path, channel count/label alignment, MCHP signature handling, fixed-region conflicts, temp `-ENODATA`, fan 16-bit reads, and module unload region release.

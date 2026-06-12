# Research: sources/linux/arch/mips/cavium-octeon/flash_setup.c

## Purpose
Implements an Octeon bootbus flash platform driver that discovers a flash chip from device tree and bootbus CSR state, then exposes it through the Linux MTD map layer.

## Important APIs/Data Structures
- Module-global state: `static struct map_info flash_map`, `static struct mtd_info *mymtd`, and `part_probe_types[]`.
- Serialized map accessors: `octeon_flash_map_read()`, `octeon_flash_map_write()`, `octeon_flash_map_copy_from()`, and `octeon_flash_map_copy_to()`.
- Driver hooks: `octeon_flash_probe()` and `octeon_flash_init()`.
- Uses `union cvmx_mio_boot_reg_cfgx` to decode bootbus chip-select configuration.

## Control Flow
The platform driver matches `compatible = "cfi-flash"`. Probe reads the chip-select index from the node’s `reg` property, then reads `CVMX_MIO_BOOT_REG_CFGX(cs)` to discover whether the region is enabled, its base address, and bus width. If valid, it builds a `map_info` named `"phys_mapped_flash"`, maps the physical range with `ioremap()`, installs semaphore-protected read/write/copy methods, probes the flash via `do_map_probe("cfi_probe")`, and if successful registers MTD partitions using cmdline and optional RedBoot probes.

## Dependencies
Depends on the Linux MTD map framework, platform device/of matching, the global `octeon_bootbus_sem`, and Octeon bootbus CSR definitions.

## Integration Points
Integrates firmware-established bootbus mapping with the Linux MTD subsystem. Partition parsing allows kernel command line or RedBoot metadata to define subdevices on top of the probed flash.

## Risks
The code assumes the bootloader arranged flash to fit below `0x1fc00000`, with aliasing semantics described in comments. There is no remove path or cleanup on partial failure. Probe also trusts the DT `reg` property to index the correct bootbus chip select.

## Test/Build Signals
Runtime signals include the `pr_notice()` describing mapped flash size/base and `pr_err()` if MTD registration fails. Successful probing should create an MTD device and any parsed partitions.

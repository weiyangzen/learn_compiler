# Research: sources/linux/drivers/bcma/scan.c

## Purpose
This file scans the BCMA enumeration ROM (EROM), converts raw component descriptors into `struct bcma_device` instances, maps core/wrapper addresses on SoC hosts, and fills bus chip-identification metadata. It is the discovery layer the rest of BCMA initialization depends on.

## Important APIs/Data Structures
- Device-name lookup tables `bcma_arm_device_names`, `bcma_bcm_device_names`, and `bcma_mips_device_names`.
- EROM parsing helpers: `bcma_erom_get_ci`, `bcma_erom_get_mst_port`, `bcma_erom_get_addr_desc`, `bcma_erom_is_end`, `bcma_erom_is_bridge`, `bcma_erom_skip_component`.
- `static int bcma_get_next_core(...)`: parses one core/component into a populated `struct bcma_device`.
- `void bcma_detect_chip(struct bcma_bus *bus)`: reads ChipCommon ID registers to populate `bus->chipinfo`.
- `int bcma_bus_scan(struct bcma_bus *bus)`: top-level scan entry used by the bus core.

## Control Flow
- `bcma_detect_chip()` first switches the scan window to `BCMA_ADDR_BASE`, then reads `BCMA_CC_ID` to extract chip ID, revision, and package fields.
- `bcma_bus_scan()` bails out if cores were already discovered, reads the EROM base from ChipCommon, maps that region for SoC hosts or reuses PCI MMIO for PCI hosts, then iterates until the EROM end marker or an error.
- Each iteration allocates a new `struct bcma_device` and calls `bcma_get_next_core()`.
- `bcma_get_next_core()` parses two component-info entries, validates manufacturer/revision/class constraints, rejects bridges and wrapper-less unsupported components, collects master/slave ports plus wrapper addresses, and for SoC hosts ioremaps both the core register window and optional wrapper window.
- Successfully parsed cores get a sequential `core_index`, a derived `core_unit` based on prior cores of the same ID, a prepared `struct device` via `bcma_prepare_core()`, and a final insertion into `bus->cores`.

## Dependencies
- EROM bit definitions from `scan.h`.
- BCMA private definitions and bus/core structures from `bcma_private.h` and public BCMA headers.
- `bcma_prepare_core()` from `main.c`.
- PCI config-window switching for PCI-hosted buses and `ioremap()` for SoC-hosted buses.

## Integration Points
- `main.c` depends on `bcma_detect_chip()` during bus setup and `bcma_bus_scan()` during both early and full registration.
- SoC host accessors rely on `scan.c` to populate `core->io_addr` and `core->io_wrap`.
- All later core-specific initialization depends on correct `id`, `addr`, `wrap`, `core_index`, and `core_unit` values established here.

## Risks
- The parser is intentionally permissive toward some wrapper-less cores and intentionally skips bridges; maintaining that allowlist is hardware-sensitive.
- Error handling is mixed: some malformed components are skipped as non-fatal, while others abort the whole scan.
- At function exit, the SoC path unmaps `eromptr` rather than preserving the original mapping base; if `eromptr` has advanced, that is a potential maintainability concern and worth rechecking against kernel expectations.

## Test/Build Signals
- Logs each discovered core with manufacturer, core ID, revision, and class.
- Successful scans produce a nonzero `bus->nr_cores` and stable `bus->cores` ordering consumed later by bus registration.
- Failures typically surface as `"Failed to scan"` from `main.c` or missing core-specific init later.

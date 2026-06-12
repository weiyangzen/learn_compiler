# Research: sources/linux/drivers/char/hw_random/amd-rng.c

## Purpose
Supports AMD 768/8111 chipset RNG hardware through PCI config discovery and PM I/O port access, exposing it as a legacy hwrng backend.

## Important APIs/data structures
- `struct amd768_priv { iobase, pcidev, pmbase }`.
- hwrng hooks: `amd_rng_init()`, `amd_rng_cleanup()`, `amd_rng_read()`.
- Module lifecycle: `amd_rng_mod_init()`, `amd_rng_mod_exit()`.
- Static device table `pci_tbl[]` used for manual PCI scanning.

## Control flow
- Module init scans all PCI devices for a supported southbridge, reads PM base config, reserves the PM I/O region, maps it with `ioport_map()`, and registers `amd_rng`.
- `init()` flips PCI config bits to enable RNG logic and PMIO decoding.
- `read()` loops until enough 32-bit words are available, sleeping roughly 128 microseconds between polls when `wait` is true.
- Module exit unregisters the hwrng, unmaps the I/O ports, releases the region, and drops the PCI device reference.

## Dependencies
- PCI config access, legacy I/O port mapping, and the hwrng core.
- Hardware-specific PM base layout and RNG registers.

## Integration points
- Integrates with the hwrng core via a single global `struct hwrng amd_rng`.
- Uses manual PCI enumeration rather than a full `pci_driver`, so no hotplug path exists.

## Risks
- Old manual PCI scanning/model means only one device instance is supported.
- Init and cleanup rely on chipset config bits behaving exactly as documented.
- Read path may return short data if the timeout budget expires.

## Test/build signals
- Runtime logs indicate detection, PM region conflicts, mapping failures, and registration failures.
- There are no self-tests; successful module init plus nonzero hwrng reads are the practical validation.

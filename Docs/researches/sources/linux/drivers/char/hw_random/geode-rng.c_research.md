# Research: sources/linux/drivers/char/hw_random/geode-rng.c

## Purpose
Provides a minimal AMD Geode LX RNG backend using PCI discovery and direct MMIO access to the AES/RNG block.

## Important APIs/data structures
- `struct amd_geode_priv { pcidev, membase }`.
- Legacy hwrng callbacks `geode_rng_data_present()` and `geode_rng_data_read()`.
- Module lifecycle `geode_rng_init()` / `geode_rng_exit()`.

## Control flow
- Module init manually scans PCI devices for the Geode AES device, allocates private state, ioremaps BAR0, and registers the global `geode_rng`.
- `data_present()` polls the status register with short delays up to 20 times.
- `data_read()` returns a single 32-bit word from the data register.
- Exit unregisters the hwrng, unmaps MMIO, and drops the PCI device reference.

## Dependencies
- PCI core, MMIO mapping, and the legacy `data_present`/`data_read` hwrng interface.

## Integration points
- Registers directly with `rng-core` as `"geode"`.
- Like `amd-rng.c`, it is not a real `pci_driver`, so it assumes static hardware presence.

## Risks
- Only one device instance is supported and hotplug is ignored.
- Polling-only read availability may return zero data frequently under nonblocking use.

## Test/build signals
- Runtime detection prints `AMD Geode RNG detected`; failures include map or registration errors.
- Successful registration and nonempty `/dev/hwrng` reads are the practical validation.

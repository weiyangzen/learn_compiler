# Research: sources/linux/drivers/char/hw_random/intel-rng.c

## Purpose
Implements support for Intel chipset RNG hardware located at a fixed firmware-mapped address, with optional firmware-hub presence detection that temporarily halts the machine.

## Important APIs/data structures
- Global hwrng object `intel_rng` using `data_present`/`data_read`.
- Low-level helpers `hwstatus_get()`, `hwstatus_set()`, `intel_rng_data_present()`, `intel_rng_data_read()`.
- Firmware-hub detection helpers `intel_init_hw_struct()` and `intel_rng_hw_init()`.
- Module parameter `no_fwh_detect`.
- Module lifecycle `intel_rng_mod_init()` / `intel_rng_mod_exit()`.

## Control flow
- Module init finds a supported LPC bridge PCI device, optionally verifies the presence of an Intel firmware hub by temporarily enabling FWH decode/write access and issuing Read-ID commands under `stop_machine()`, then maps the fixed RNG MMIO address.
- It verifies `INTEL_RNG_PRESENT`, registers the hwrng, and leaves init/cleanup to flip the hardware enabled bit.
- `data_present()` polls the status byte up to 20 times; `data_read()` returns one byte from the data register.
- Exit unregisters the hwrng and unmaps the fixed RNG address.

## Dependencies
- PCI config space, fixed MMIO mappings for FWH/RNG regions, `stop_machine()`, and the hwrng core.
- Hardware assumptions are specific to older Intel southbridges and firmware hubs.

## Integration points
- Manual PCI scanning selects a single matching bridge; there is no pci_driver.
- Optional FWH detection is a safety gate before trusting the fixed RNG window.

## Risks
- The FWH detection path is invasive: it changes chipset decode/write-enable bits and stops the entire machine.
- Read granularity is only one byte.
- Firmware-hub detection can be blocked by BIOS lock bits, making support dependent on firmware setup.

## Test/build signals
- Runtime logs clearly report FWH absence, firmware-space lock warnings, RNG presence failures, and registration status.
- Practical validation is successful detection on legacy chipsets and readable `/dev/hwrng` bytes.

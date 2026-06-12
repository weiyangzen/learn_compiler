# Research: sources/linux/drivers/bus/uniphier-system-bus.c

## Purpose
This driver programs the Socionext UniPhier external system bus controller from device-tree `ranges`, establishing chip-select bank windows before creating child devices attached to that bus.

## Important APIs/Data Structures
- `struct uniphier_system_bus_bank`: stores normalized `base`/`end` address windows per bank.
- `struct uniphier_system_bus_priv`: per-device state with the mapped controller registers and eight bank descriptors.
- Core helpers: `uniphier_system_bus_add_bank()`, `uniphier_system_bus_check_overlap()`, `uniphier_system_bus_check_boot_swap()`, `uniphier_system_bus_set_reg()`.
- Entry points: `uniphier_system_bus_probe()` and resume hook `uniphier_system_bus_resume()`.

## Control Flow
- Probe allocates state, ioremaps controller registers, parses all OF ranges, and converts each range into a bank window using address alignment and mask rounding rules required by hardware.
- It rejects duplicate banks, invalid parent mappings, over-32-bit addresses, and overlapping windows.
- Before programming registers, it checks the boot-swap bit and swaps bank0/bank1 descriptors when firmware boot remapping is active.
- `uniphier_system_bus_set_reg()` writes one SBC_BASE register per bank, using dummy values for unused bank0/1 because those banks cannot truly be disabled in hardware.
- Once registers are committed, probe calls `of_platform_default_populate()` to instantiate downstream devices. Resume simply reapplies the bank register state.

## Dependencies
- OF range parsing and platform-device frameworks.
- MMIO accessors for SBC registers.
- Child enumeration through `of_platform_default_populate()`.

## Integration Points
- The DT `ranges` property is the main input contract; upper 32 bits of `bus_addr` encode the bank number.
- Downstream flash or external-memory devices depend on this driver to establish the visible address decode before they probe.
- Resume integration is minimal but important because the controller state may be lost across system sleep.

## Risks
- Address normalization logic is hardware-specific; mistakes would silently remap the wrong physical regions.
- Dummy programming for unused bank0/1 is non-obvious and easy to break in refactors.
- Overlap checks are software-only; malformed DT data causes probe failure rather than partial bring-up.

## Test/Build Signals
- Build signal: OF-matched platform driver registration under `socionext,uniphier-system-bus`.
- Probe signal: successful child population implies the bank registers were accepted.
- Resume signal: external bus devices should remain reachable after sleep/resume.
- Failure signals include explicit `dev_err()` messages for duplicate banks, unsupported bank numbers, bad mappings, or overlapping regions.

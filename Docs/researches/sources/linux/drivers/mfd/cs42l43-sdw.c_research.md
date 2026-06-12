# Research: sources/linux/drivers/mfd/cs42l43-sdw.c

## Purpose
This file implements the SoundWire front end for the CS42L43/CS42L43B MFD core. It describes SoundWire port capabilities, manages attach/detach status for the shared core, clears SoundWire-specific interrupt latches, tracks bus-clock frequency for PLL users, creates a SoundWire regmap, and delegates chip setup to `cs42l43_dev_probe()`.

## Important APIs and Data Structures
`cs42l43_sdw_regmap` is a 32-bit, 4-byte-stride, little-endian regmap using the core default table and register classification helpers. `CS42L43_SDW_PORT()` builds `sdw_dpn_prop` entries for source ports 1-4 and sink ports 5-7, each with full data-port support and 24-bit maximum word size.

`cs42l43_read_prop()` fills `struct sdw_slave_prop` with domain IRQ, paging, wake, parity quirk, SCP interrupt mask, and copied source/sink port descriptors. `cs42l43_sdw_update_status()` updates `cs42l43->attached` and completes attach/detach completions. `cs42l43_sdw_interrupt()` clears Cirrus GEN interrupt status outside the generic IRQ handler. `cs42l43_sdw_bus_config()` records `sdw_freq` and rejects bus-clock changes while the SoundWire PLL is active. `cs42l43_sdw_probe()` allocates state, stores the `sdw_slave`, creates the regmap, and calls the shared probe.

## Control Flow
The SoundWire bus asks `read_prop()` for capabilities before normal device operation. During enumeration, `update_status()` marks attachment, unmasks the generic interrupt indication register, and completes `device_attach`; on detach it clears attachment state, reinitializes the attach completion, and completes `device_detach`. The common core uses these completions when soft reset or runtime resume requires the device to leave and rejoin the bus.

Probe allocates `struct cs42l43`, records the slave pointer and variant from the SoundWire ID table, creates the SoundWire regmap, and enters `cs42l43_dev_probe()`. Bus configuration changes are serialized under `pll_lock`, allowing clock updates only when the CS42L43 SoundWire PLL is inactive.

## Dependencies
The file depends on the Linux SoundWire slave framework, SoundWire register definitions, regmap SoundWire support, module device tables, PM, and CS42L43 MFD headers. It relies on common-core exported defaults, register helper callbacks, `cs42l43_dev_probe()`, and `cs42l43_pm_ops`.

## Integration Points
The SoundWire ID table matches manufacturer ID `0x01FA` with part IDs `0x4243` and `0x2A3B`. Attach/detach completions integrate tightly with `cs42l43.c` soft reset, firmware update, and runtime resume paths. `use_domain_irq` and the slave IRQ feed the core regmap IRQ chip. `sdw_freq`, `sdw_pll_active`, and `pll_lock` are shared with child functionality that controls clocking.

## Risks
Attach/detach timing is central: the core can time out during firmware-update resets if SoundWire status callbacks do not arrive. `cs42l43_sdw_update_status()` writes interrupt masks with no PM and assumes those registers are reachable at attach time. Bus clock changes are refused while the PLL is active, so ordering with audio/clock clients matters. The little-endian SoundWire regmap differs from the big-endian I2C wrapper; using the wrong transport configuration would corrupt register access.

## Test/Build Signals
Build should verify SoundWire framework symbols, namespace imports, and common CS42L43 exports. Runtime signals include successful SoundWire enumeration, correct source/sink port exposure, attach and detach debug messages around resets, GEN interrupt status clearing, stable `sdw_freq` updates, core boot completion after attach, and MFD child registration.

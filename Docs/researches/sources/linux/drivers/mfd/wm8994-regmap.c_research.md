# Research: sources/linux/drivers/mfd/wm8994-regmap.c

## Purpose
This file defines the regmap cache policy for WM1811, WM8994, and WM8958 codec-family devices. It supplies default register tables, readable-register filters, volatile-register filters, and exported `struct regmap_config` instances used by the WM8994 core after chip identification.

## Important APIs/Data Structures
- `wm1811_defaults`, `wm8994_defaults`, and `wm8958_defaults` are large `struct reg_default` tables for regcache initialization.
- `wm1811_readable_register()`, `wm8994_readable_register()`, and `wm8958_readable_register()` define valid register address spaces per chip variant.
- `wm8994_volatile_register()`, `wm1811_volatile_register()`, and `wm8958_volatile_register()` identify status, reset, interrupt, firmware, and other hardware-changing registers that must bypass normal cache assumptions.
- Exported configs `wm1811_regmap_config`, `wm8994_regmap_config`, and `wm8958_regmap_config` use 16-bit registers, 16-bit values, `REGCACHE_MAPLE`, chip-specific defaults, and chip-specific access predicates.
- `wm8994_base_regmap_config` is the minimal 16-bit/16-bit config used before the core knows the exact chip identity.

## Control Flow
There is no active probe flow in this file. The WM8994 core first creates a bus regmap with `wm8994_base_regmap_config`, reads the device ID and revision, then calls `regmap_reinit_cache()` with one of the exported chip-specific configs. Later register accesses flow through regmap, which calls the readable and volatile predicates to decide whether an address is valid and whether cache reads/writes are safe.

## Dependencies
- WM8994 public core and register headers provide register addresses, masks, and `struct wm8994`.
- Linux regmap and device headers provide `struct reg_default`, `struct regmap_config`, and callback types.
- Some WM1811 volatile decisions inspect `dev_get_drvdata(dev)` to read `cust_id` and `revision` from the parent `struct wm8994`.

## Integration Points
- `wm8994-core.c` imports these configs through local `"wm8994.h"` and selects one after hardware ID detection.
- The ALSA codec, GPIO, regulator, and IRQ subdevices share the same regmap, so these access predicates gate more than just the MFD core.
- Runtime PM suspend/resume in the core relies on these defaults and volatile rules when marking the cache dirty and syncing it back to hardware.

## Risks
- Incorrect readable ranges can block legitimate codec features or permit writes to reserved/invalid silicon addresses.
- Incorrect volatile markings can leave stale status, interrupt, firmware, or reset values in cache, especially across runtime suspend.
- The WM1811 GPIO 6 volatility rule depends on revision/customer ID state already being populated in driver data.
- The file is table-heavy; mechanical edits are easy to compile but hard to validate without hardware register tests.

## Test/Build Signals
- Build signal is successful export and link of all four regmap configs referenced by the core.
- Runtime probe should successfully reinitialize the regcache after chip ID detection.
- Cache behavior can be validated through suspend/resume register restoration, interrupt status reads, firmware/status register reads, and codec feature tests that touch variant-specific register ranges.

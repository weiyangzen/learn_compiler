# Research: sources/linux/drivers/net/wireless/intel/iwlegacy/Makefile

## Purpose

The `Makefile` maps iwlegacy Kconfig symbols to kernel objects. It builds the shared iwlegacy support object and device-specific modules for Intel 4965 and 3945, with optional debugfs object inclusion.

## Important APIs/Data Structures

- `obj-$(CONFIG_IWLEGACY) += iwlegacy.o` builds the shared iwlegacy object.
- `iwlegacy-objs := common.o` defines the shared base object list.
- `iwlegacy-$(CONFIG_IWLEGACY_DEBUGFS) += debug.o` conditionally adds common debugfs support.
- `obj-$(CONFIG_IWL4965) += iwl4965.o` builds the 4965 module.
- `iwl4965-objs := 4965.o 4965-mac.o 4965-rs.o 4965-calib.o` defines the required 4965 implementation units.
- `iwl4965-$(CONFIG_IWLEGACY_DEBUGFS) += 4965-debug.o` conditionally adds 4965 debugfs support.
- `obj-$(CONFIG_IWL3945) += iwl3945.o` and `iwl3945-objs := 3945-mac.o 3945.o 3945-rs.o` define the 3945 module.
- `iwl3945-$(CONFIG_IWLEGACY_DEBUGFS) += 3945-debug.o` conditionally adds 3945 debugfs support.

## Control Flow

There is no runtime control flow. Kbuild evaluates the `CONFIG_*` variables and expands each module's object list. Device-specific modules are separate (`iwl4965.o` and `iwl3945.o`), while `iwlegacy.o` carries common code selected by either hardware driver through Kconfig.

The line `iwlegacy-objs += $(iwlegacy-m)` appends conditional shared objects collected through `iwlegacy-$(CONFIG_...)`, which is how `debug.o` becomes part of the shared module/object when debugfs is enabled.

## Dependencies

The Makefile depends on Kconfig symbols from the adjacent `Kconfig` file. It assumes the referenced source files exist in the same directory and that common interfaces link correctly across `common.o`, device-specific objects, mac80211-facing files, rate-scaling files, calibration files, and optional debug files.

For the 4965 subset, this file ties `4965.c`, `4965-rs.c`, and `4965.h` to the rest of the required implementation units: `4965-mac.o` and `4965-calib.o`, plus optional `4965-debug.o`.

## Integration Points

- Kernel module names come directly from `obj-*`: `iwlegacy`, `iwl4965`, and `iwl3945`.
- `CONFIG_IWL4965` pulls in `4965.o` and `4965-rs.o`, so the operations/configuration table and rate-control registration code are part of the same module.
- `CONFIG_IWLEGACY_DEBUGFS` must be consistent with debugfs declarations in headers and callback tables.

## Risks

- Missing an object from `iwl4965-objs` would produce unresolved symbols for prototypes declared in `4965.h` or callbacks referenced by `il4965_ops`.
- Incorrect conditional debugfs object inclusion would break builds when debugfs callbacks are declared or referenced under matching config guards.
- The shared-object aggregation via `$(iwlegacy-m)` is compact but easy to misread; future conditional shared objects must follow the same naming pattern.

## Test/Build Signals

- Building with `CONFIG_IWL4965=m` should produce an `iwl4965.ko` containing `4965.o`, `4965-mac.o`, `4965-rs.o`, and `4965-calib.o`.
- Enabling `CONFIG_IWLEGACY_DEBUGFS` should additionally compile and link `debug.o`, `4965-debug.o`, and `3945-debug.o` for their respective modules.
- Link success is the main signal that the object list matches the declarations in `4965.h` and the operation tables in `4965.c` and `4965-rs.c`.

# Research: sources/linux/drivers/pinctrl/vt8500/pinctrl-wmt.h

## Purpose
This header defines the shared data contract used by Wondermedia/WMT pinctrl SoC drivers and the common implementation in `pinctrl-wmt.c`. It describes bank register offsets, pin encoding, group construction, and the probe entry point.

## Important APIs/Data Structures
`NO_REG` marks an unavailable hardware register. `WMT_PINCTRL_BANK()` initializes one `struct wmt_pinctrl_bank_registers` entry. `WMT_PIN()`, `WMT_BANK_FROM_PIN()`, and `WMT_BIT_FROM_PIN()` encode and decode bank/bit pairs into a single pin number. `struct wmt_pinctrl_data` is the central handoff object containing device state, MMIO base, bank table, pin descriptors, group names, counts, and embedded GPIO/pinctrl registration objects. The public function is `wmt_pinctrl_probe()`.

## Control Flow
SoC-specific code initializes a `wmt_pinctrl_data` instance with static bank, pin, and group metadata, then calls `wmt_pinctrl_probe()`. The common C file fills runtime fields such as `base`, `dev`, `pctl_dev`, and `gpio_chip`, then registers framework objects using the static metadata.

## Dependencies
The header includes `linux/gpio/driver.h` and relies on pinctrl types such as `struct pinctrl_dev` and `struct pinctrl_pin_desc` being available through transitive kernel headers in users. It is paired directly with `pinctrl-wmt.c`.

## Integration Points
The macros are meant to be used in chip-specific pin tables under `drivers/pinctrl/vt8500/`. The encoded pin numbers must match device-tree `wm,pins` values and the bank register table consumed by the implementation.

## Risks
The header exposes raw counts and pointers; the common driver trusts them. Mismatched `npins`, `ngroups`, `nbanks`, or group arrays can lead to failed pin matching or invalid bank selection. `WMT_GROUP()` describes multi-pin groups, but the common implementation reports one pin per group selector, so SoC data should match that expectation.

## Test/Build Signals
Compile success depends on every including SoC driver populating all required fields before probe. Runtime tests should verify that encoded pin constants select the intended bank bit and that `NO_REG` is used consistently for SoC banks lacking enable or pull registers.

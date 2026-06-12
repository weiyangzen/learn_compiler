# Research: sources/linux/drivers/pinctrl/intel/pinctrl-tangier.c

## Purpose
This file implements the reusable Intel Tangier pinctrl driver core. Unlike the table-only Intel PCH files, it provides pinctrl, pinmux, and pinconf callbacks that operate on Tangier `BUFCFG` registers and exports `devm_tng_pinctrl_probe()` for SoC-specific Tangier-family platform drivers.

## Important APIs/Data Structures
- `devm_tng_pinctrl_probe(struct platform_device *pdev)`: exported probe helper that copies match data, maps MMIO, resolves family register bases, and registers the pinctrl device.
- `struct tng_pinctrl` and `struct tng_family`: private controller and per-family register layout objects defined in the companion header.
- `tng_pinctrl_ops`, `tng_pinmux_ops`, `tng_pinconf_ops`: callback tables registered with the pinctrl core.
- `BUFCFG_*` masks and shifts: hardware fields for mux mode, pull-up/down strength, slew rate, input/output override, and open-drain control.
- `intel_pingroup` and `intel_function`: shared Intel group/function descriptions consumed by the callbacks.

## Control Flow
Lookup helpers first map a pin to a family and then to the per-pin `BUFCFG` register. Pinctrl callbacks return group/function names and pins from the SoC descriptor. `tng_pinmux_set_mux()` verifies that every pin in a group is accessible, then writes the group mode to each `BUFCFG` under the raw spinlock; GPIO request similarly forces the pin mode to GPIO. Pinconf get decodes current register fields into generic pinconf parameters, while pinconf set validates supported parameters and updates selected bits under the lock. Group configuration applies pin configuration to each pin in a group.

## Dependencies
The driver depends on Linux pinctrl, pinmux, and generic pinconf APIs, `devm_pinctrl_register()`, platform MMIO resource mapping, device property match data, raw spinlocks, and shared Intel pin group/function types from `pinctrl-intel.h`. It exports its probe helper under the `PINCTRL_TANGIER` namespace for SoC-specific drivers.

## Integration Points
SoC-specific Tangier drivers provide match data containing pins, groups, functions, and families. This file supplies the implementation that the pinctrl core, GPIO request path, and generic pinconf consumers call. Debugfs pin display uses `tng_pin_dbg_show()` to expose GPIO/mux mode and raw register state.

## Risks
Protected families return `-EBUSY` or `-ENOTSUPP`, so descriptors must correctly flag firmware-owned register blocks. Pinconf only supports a defined subset of generic parameters and rejects unsupported pull strengths. Register writes are serialized, but the driver assumes that `tng_get_bufcfg()` succeeds after availability checks. A wrong family base or `pin_base`/`npins` range can direct writes to the wrong MMIO word.

## Test/Build Signals
Build signals include successful compilation of the exported Tangier helper and any SoC driver that imports `PINCTRL_TANGIER`. Runtime validation should cover pinctrl registration, group mux selection, GPIO request mode switching, pull-up/down strengths `910`, `2000`, `20000`, and `50000`, open-drain toggling, slew-rate changes, protected-family rejection, and debugfs pin state display.

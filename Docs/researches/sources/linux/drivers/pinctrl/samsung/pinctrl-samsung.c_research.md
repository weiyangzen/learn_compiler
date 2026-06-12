# Research: sources/linux/drivers/pinctrl/samsung/pinctrl-samsung.c

## Purpose

This file is the common Samsung pinctrl, pinmux, pinconf, and gpiolib platform driver. It turns SoC-specific bank tables into pin descriptors, parses Samsung pinctrl DT nodes, registers pinctrl and GPIO chips, wires optional EINT setup callbacks, and saves/restores pin state around suspend.

## Important APIs/Data Structures

- `cfg_params` maps DT properties such as `samsung,pin-pud`, `samsung,pin-drv`, `samsung,pin-con-pdn`, and `samsung,pin-pud-pdn` to packed Samsung pin configuration values.
- Pinctrl ops are exposed through `samsung_pctrl_ops`, `samsung_pinmux_ops`, and `samsung_pinconf_ops`.
- Gpiolib operations are collected in `samsung_gpiolib_chip`, including direction, get/set, `to_irq`, pin ranges, and bias configuration.
- `samsung_pinctrl_get_soc_data()` is the key bridge from matched OF data and `pinctrl` aliases to runtime `struct samsung_pin_bank` objects.
- `samsung_pinctrl_probe()` owns the platform-device lifecycle: data allocation, resource mapping, retention init, clock setup, pinctrl registration, EINT init, pull-value init, GPIO registration, and pinctrl enable.
- PM entry points `samsung_pinctrl_suspend()` and `samsung_pinctrl_resume()` save/restore generic pin registers and call SoC-specific callbacks.

## Control Flow

- The platform driver registers at `postcore_initcall()` under the name `samsung-pinctrl`.
- On probe, OF match data identifies a family-specific `samsung_pinctrl_of_match_data`; the `pinctrl` alias selects the controller instance within that family.
- The resource-mapping loop maps the primary MMIO resource plus optional extra resources, then assigns each bank's `pctl_base`, `eint_base`, pin base, name, type, EINT metadata, and fwnode.
- `samsung_pinctrl_register()` creates global pin descriptors with names like `<bank>-<pin>`, builds DT-derived pin groups/functions, and registers a pinctrl device.
- DT mapping converts pinctrl state nodes into mux maps and config maps by reading `samsung,pins`, optional `samsung,pin-function`, and optional Samsung config properties.
- Probe then calls family EINT init hooks if present, initializes pull encoding values, registers one GPIO chip per bank, enables the pinctrl device, and stores driver data.
- Suspend enables the clock, saves registers for banks with powerdown config support, calls SoC-specific bank suspend hooks, disables the clock, then enables retention. Resume reverses the sequence by calling SoC resume hooks, restoring saved registers, and disabling retention.

## Dependencies

- Uses Linux platform-driver, OF, pinctrl, pinmux, pinconf, gpiolib, clock, GPIO fwnode, IRQ-domain, and PM APIs.
- Consumes hardware descriptions and callbacks declared in `pinctrl-samsung.h` and provided by `pinctrl-exynos-arm.c`, `pinctrl-exynos-arm64.c`, and `pinctrl-s3c64xx.c`.
- Uses optional Exynos-specific and S3C-specific OF data depending on `CONFIG_PINCTRL_EXYNOS_ARM`, `CONFIG_PINCTRL_EXYNOS_ARM64`, and `CONFIG_PINCTRL_S3C64XX`.

## Integration Points

- Device tree is the main integration surface: compatible strings select SoC data, `pinctrl` aliases select controller instances, child bank nodes bind GPIO chips, and pinctrl state nodes provide mux/config data.
- Pinctrl subsystem integration exposes groups, functions, config set/get, and pin debug output.
- Gpiolib integration exposes per-bank GPIO chips and maps GPIO offsets back to the pinctrl ranges and optional IRQ domains.
- SoC files integrate through `struct samsung_pin_ctrl` callbacks for EINT initialization, pull-value initialization, retention, suspend, and resume.

## Risks

- Probe depends on correct OF aliases; a missing or out-of-range alias prevents the controller from binding.
- Bank fwnode matching is name-based and accepts either `<bank>-gpio-bank` or `<bank>` child names; DT naming drift can leave GPIO chips with missing fwnodes.
- Register access uses optional clock enable/disable around many operations. Clock failures leave pin or GPIO operations incomplete.
- PM save only covers banks with `PINCFG_TYPE_CON_PDN` width. Bank-type data must accurately report which registers are lost during suspend.
- There is an apparent duplicated `continue;` in the suspend path after checking `PINCFG_TYPE_CON_PDN`; it is harmless unreachable duplication but worth preserving awareness during edits.

## Test/Build Signals

- Build signal: enabling Samsung pinctrl configs should compile this file plus the selected SoC data without unresolved `*_of_data` symbols.
- Probe signal: logs should not report missing alias IDs, missing memory resources, failed ioremap, or missing bank nodes.
- DT signal: pinctrl states with `samsung,pins` and Samsung config properties should create maps and allow pinmux selection.
- Runtime signal: each bank should register as a GPIO chip, `gpio_to_irq()` should succeed only for banks with IRQ domains, and pinconf bias requests should update PUD registers.
- PM signal: suspend/resume should preserve pin configuration and coordinate retention callbacks without clock-enable failures.

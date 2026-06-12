# Research: sources/linux/drivers/pinctrl/samsung/pinctrl-samsung.h

## Purpose

This header defines the shared data model and helper macros for Samsung pinctrl drivers. It is the contract between the common Samsung platform driver, SoC-specific bank-description files, pinctrl/pinmux/pinconf code, GPIO integration, interrupt setup, and retention/power-management hooks.

## Important APIs/Data Structures

- `enum pincfg_type` names the register-backed configuration classes: function, data, pull, drive, powerdown function, and powerdown pull.
- `PINCFG_PACK()`, `PINCFG_UNPACK_TYPE()`, and `PINCFG_UNPACK_VALUE()` encode Samsung pin configuration type/value pairs into a compact integer used by DT parsing and pinconf operations.
- `enum eint_type` distinguishes banks with no EINT support, GPIO EINTs, wakeup EINTs, and muxed wakeup EINTs.
- `struct samsung_pin_bank_type` describes bit widths and register offsets for each configuration class.
- `struct samsung_pin_bank_data` is the static/init-time bank descriptor; `struct samsung_pin_bank` is the runtime bank object with MMIO bases, IRQ domain/chip, GPIO chip, pin range, lock, and PM save storage.
- `struct samsung_retention_data` and `struct samsung_retention_ctrl` separate static retention register descriptions from runtime retention control callbacks and state.
- `struct samsung_pin_ctrl` describes one controller instance with bank arrays, resource count, retention data, EINT init callbacks, pull-value init, and PM callbacks.
- `struct samsung_pinctrl_drv_data` holds per-device runtime state, including pinctrl descriptors, group/function arrays, banks, clock, retention control, and PM callback pointers.
- `PIN_GROUP()` and `PMX_FUNC()` are helper initializers for pin groups and functions.
- Extern declarations publish all SoC-specific `samsung_pinctrl_of_match_data` objects consumed by the common driver.

## Control Flow

- SoC files fill arrays of `samsung_pin_bank_data` and `samsung_pin_ctrl` using this header's types.
- The common probe copies static bank data into runtime `samsung_pin_bank` entries, assigns MMIO bases and fwnodes, and stores the selected callbacks in `samsung_pinctrl_drv_data`.
- DT parsing creates `samsung_pin_group` and `samsung_pmx_func` instances used by pinctrl and pinmux ops.
- GPIO and interrupt code use each runtime bank's `gpio_chip`, `irq_domain`, `irq_chip`, EINT metadata, and spinlock.
- PM code uses `pm_save`, retention control structures, and optional SoC callbacks to preserve state across suspend/resume.

## Dependencies

- Includes Linux pinctrl, pinmux, pinconf, pinctrl consumer/machine, and GPIO driver headers.
- Relies on Linux core types such as `struct device`, `struct clk`, `struct irq_domain`, `struct fwnode_handle`, `struct gpio_chip`, `atomic_t`, and raw spinlocks via included or transitive headers in implementation files.
- Used by all listed Samsung implementation files and by the SoC-specific Exynos header.

## Integration Points

- This header is the ABI-like internal interface between declarative SoC data and the common Samsung driver.
- The `struct samsung_pin_ctrl` callback fields allow Exynos and S3C64xx code to plug EINT, pull encoding, retention, and PM behavior into generic probe and PM paths.
- The extern `*_of_data` declarations are referenced by the common OF match table and defined by the SoC data files.
- The pin group/function structures integrate with the Linux pinctrl core, while `samsung_pin_bank` integrates with gpiolib and IRQ domains.

## Risks

- Field meanings in `samsung_pin_bank_data` and `samsung_pin_bank` are tightly coupled with multiple implementation files; adding or reinterpreting a field requires coordinated updates across table macros and EINT code.
- Packed config values reserve only 8 bits for type and 8 bits for value, so larger configuration values would not fit this encoding.
- `PIN_NAME_LENGTH` is fixed at 10, and the common driver relies on bank names plus numeric suffixes fitting inside that limit.
- Static `__initconst` SoC data is copied during probe; runtime code must not retain direct pointers to init-only bank arrays after initialization.
- `EINT_TYPE_WKUP_MUX` can be assigned at runtime by the Exynos wakeup init path, so code should not assume EINT type is immutable after static bank copy.

## Test/Build Signals

- Build signal: all SoC files and the common driver should agree on structure fields and extern `*_of_data` declarations.
- Static signal: bank macros in SoC files should initialize every required field for the register layout they target.
- Runtime signal: pin descriptors, GPIO chips, IRQ domains, and PM callbacks should all derive coherent state from the same runtime `samsung_pin_bank` objects.
- DT signal: pin group and function names created from this model must match `samsung,pins` and pin function state nodes used by platform device trees.

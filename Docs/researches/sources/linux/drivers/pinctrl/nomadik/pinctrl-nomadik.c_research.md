# Research: sources/linux/drivers/pinctrl/nomadik/pinctrl-nomadik.c

## Purpose
This is the shared Nomadik pinctrl and pinmux implementation. It registers the `pinctrl-nomadik` platform driver, binds SoC-specific pin tables from STN8815 or DB8500 data files, parses Nomadik device-tree pinctrl state syntax, programs GPIO alternate-function registers, applies pin configuration, and handles suspend/resume pinctrl states.

The implementation is tightly coupled to `gpio-nomadik`: it relies on populated `struct nmk_gpio_chip` instances for register bases, clocks, GPIO ranges, IRQ masks, and helper functions.

## Important APIs and Data Structures
- `struct nmk_pinctrl`: driver state containing the device, registered `pinctrl_dev`, selected `struct nmk_pinctrl_soc_data`, and optional PRCM register base.
- `nmk_gpio_chips[NMK_MAX_BANKS]`: global GPIO-bank registry filled by `nmk_gpio_populate_chip()` and used by pinctrl to find per-bank MMIO and clocks.
- Pin configuration bitfield macros: `PIN_NUM`, `PIN_ALT_*`, `PIN_PULL_*`, `PIN_SLPM_*`, `PIN_DIR_*`, `PIN_VAL_*`, `PIN_LOWEMI_*`, `PIN_GPIOMODE_*`, and `PIN_SLEEPMODE_*`. These pack Nomadik pin configuration into 32-bit values.
- Low-level GPIO programming helpers: `__nmk_gpio_set_mode()`, `__nmk_gpio_set_pull()`, `__nmk_gpio_set_lowemi()`, `__nmk_gpio_make_input()`, and `__nmk_gpio_set_mode_safe()`.
- PRCM helpers: `nmk_prcm_altcx_set_mode()` and `nmk_prcm_gpiocr_get_mode()` manage DB8500-style extended alternate-Cx selectors.
- Pinctrl callbacks: `nmk_get_groups_cnt()`, `nmk_get_group_name()`, `nmk_get_group_pins()`, `nmk_pin_dbg_show()`, and `nmk_pinctrl_dt_node_to_map()`.
- Pinmux callbacks: `nmk_pmx_get_funcs_cnt()`, `nmk_pmx_get_func_name()`, `nmk_pmx_get_func_groups()`, `nmk_pmx_set()`, `nmk_gpio_request_enable()`, and `nmk_gpio_disable_free()`.
- Pinconf callbacks: `nmk_pin_config_get()` and `nmk_pin_config_set()`. Get is not implemented; set applies packed Nomadik configs.
- `nmk_pinctrl_match`: OF match table for `stericsson,stn8815-pinctrl` and `stericsson,db8500-pinctrl`.
- `nmk_pinctrl_driver`: platform driver registered at `core_initcall()`.

## Control Flow
Probe allocates `struct nmk_pinctrl`, reads OF match data, and calls either `nmk_pinctrl_stn8815_init()` or `nmk_pinctrl_db8500_init()` to install SoC data. It then follows `nomadik-gpio-chips` phandles and calls `nmk_gpio_populate_chip()` to make GPIO bank state available to the pinctrl side. For DB8500-style operation it also maps the optional or required `prcm` phandle.

After the GPIO and optional PRCM setup, probe fills `nmk_pinctrl_desc.pins` and `npins` from the SoC table, registers the pinctrl device, and stores driver data.

Device-tree state parsing walks child nodes. A `function` plus `groups` property creates mux maps; Nomadik-specific properties such as `ste,input`, `ste,output`, `ste,sleep`, `ste,sleep-input`, `ste,sleep-output`, `ste,sleep-wakeup`, `ste,gpio`, and `ste,sleep-pull-disable` create pin config maps for listed `pins`. `ste,config` can point to a shared config node.

When pinmux selects a group, `nmk_pmx_set()` finds each pin's GPIO bank, enables the bank clock, masks lazy-disabled interrupts if needed, writes alternate-function bits, and disables the clock. For alternate-C selections it uses a special glitch-avoidance sequence around sleep-mode registers and IOFORCE, then updates PRCM GPIOCR bits for extended alternate-Cx selections.

Pin configuration applies pull, direction, output value, low-EMI, GPIO-mode, and sleep-mode fields by programming the corresponding GPIO bank registers.

Suspend and resume force the pinctrl device to sleep and default states through `pinctrl_force_sleep()` and `pinctrl_force_default()`.

## Dependencies
- Requires Linux pinctrl, pinmux, pinconf, GPIO, clock, OF, platform-device, and MMIO APIs.
- Depends on `linux/gpio/gpio-nomadik.h` for GPIO register offsets, `struct nmk_gpio_chip`, GPIO helper functions, SoC data structures, alternate-function constants, and PRCM descriptor definitions.
- Calls SoC-table init functions supplied by the STN8815 and DB8500 data files.
- Uses `../pinctrl-utils.h` and core pinctrl helpers for map allocation/freeing.

## Integration Points
- Device-tree bindings are exposed through compatible strings, `nomadik-gpio-chips` phandles, optional or required `prcm` phandle, `function`, `groups`, `pins`, and `ste,*` config properties.
- Integrates with `gpio-nomadik` bidirectionally: pinctrl requests GPIO chips during probe, while GPIO-side debug and PRCM mode helpers call into pinctrl-visible state.
- Integrates with the kernel pinctrl framework through `struct pinctrl_desc`, `struct pinctrl_ops`, `struct pinmux_ops`, and `struct pinconf_ops`.
- Integrates with power management through the pinctrl sleep/default states.

## Risks
- The global `nmk_gpio_chips` array and shared GPIO state make probe ordering and phandle population important. Missing GPIO chip data can prevent muxing or pin configuration.
- `find_nmk_gpio_from_pin()` assumes pins are allocated in bank order and increments by each chip's `ngpio`; unexpected bank layouts can break pin-to-bank resolution.
- Alternate-C glitch handling manipulates all banks' sleep-mode registers and clocks under a global spinlock. Errors in this path can leave clocks or sleep registers in the wrong state.
- `nmk_pin_config_get()` always returns `-EINVAL`, so users cannot rely on readback through generic pinconf.
- Device-tree parsing uses string names for pins, groups, and functions. Typos may fail at runtime rather than compile time.
- PRCM base is required for DB8500 but optional for STN8815. Incorrect device-tree PRCM wiring will block DB8500 probe.

## Test and Build Signals
- Build signal is successful compilation of the Nomadik pinctrl and GPIO support with the selected SoC tables.
- Probe logs should show GPIO chip population and `initialized Nomadik pin control driver`.
- Device-tree tests should verify mux maps from `function`/`groups`, config maps from `pins`/`ste,*`, and shared configs through `ste,config`.
- Runtime hardware tests should switch GPIO to alternate functions, exercise alternate-C groups, and verify no spurious wake interrupts during alternate-C transitions.
- Suspend/resume testing should confirm pinctrl sleep and default states are forced correctly.

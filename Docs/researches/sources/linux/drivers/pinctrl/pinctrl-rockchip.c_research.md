# Research: sources/linux/drivers/pinctrl/pinctrl-rockchip.c

## Purpose

`pinctrl-rockchip.c` is the main Rockchip SoC pin controller driver. It registers the common pinctrl, pinmux, and pinconf implementation for many Rockchip families, parses Rockchip-specific device-tree pin groups, programs mux/pull/drive/schmitt registers through syscon or MMIO regmaps, and spawns child GPIO bank devices.

The file is both a generic engine and a SoC database. The generic code handles pinctrl core callbacks, register calculations, DT parsing, PM state, and probe/remove. The bottom half declares bank layouts and `rockchip_pin_ctrl` instances for PX30, RV1103B/RV1108/RV1126, RK2928 through RK3588 variants.

## Important APIs/Data Structures

- `WRITE_MASK_VAL()` builds Rockchip write-mask register values, where high bits select writable fields and low bits carry new values.
- `PIN_BANK*` and `RK_MUXROUTE*` macros construct `struct rockchip_pin_bank` and mux-route records with compact SoC-specific metadata.
- `struct rockchip_pinctrl` is the per-controller runtime state. It stores regmaps, the selected `rockchip_pin_ctrl`, pinctrl descriptor/device, parsed groups, and parsed functions.
- `struct rockchip_pin_ctrl` is the SoC descriptor. It points at banks, mux recalculation data, route data, and optional callbacks for pull, drive-strength, and schmitt register calculation.
- `struct rockchip_pin_bank` describes each GPIO bank, including pin count, bank number, iomux/drive/pull metadata, GPIO child integration fields, IRQ/deferred state, and per-bank masks for recalculated or routed muxes.
- `struct rockchip_pin_group`, `struct rockchip_pin_config`, and `struct rockchip_pmx_func` represent parsed DT functions, groups, pin mux function numbers, and per-pin pinconf arrays.

## Control Flow

Driver registration uses `postcore_initcall(rockchip_pinctrl_drv_register)`, so this controller becomes available early enough for GPIO/pinctrl consumers.

Probe in `rockchip_pinctrl_probe()` validates the device tree node, allocates `struct rockchip_pinctrl`, selects SoC data with `rockchip_pinctrl_get_soc_data()`, resolves the GRF regmap from `rockchip,grf` or maps a direct resource for older bindings, optionally resolves `rockchip,pmu` and `rockchip,ioc1`, registers pinctrl, then calls `of_platform_populate()` to register child GPIO-bank devices.

SoC-data setup walks all banks, initializes locks, assigns global pin bases, auto-calculates mux and drive register offsets from each bank's metadata, and builds per-bank masks for mux recalculation and mux routing. This is the point where static SoC tables become runtime addressing state.

Device-tree parsing counts non-GPIO-bank children as pin functions. Each function child contains group nodes, and each group carries `rockchip,pins = <bank pin mux CONFIG>` tuples. `rockchip_pinctrl_parse_groups()` resolves banks, computes global pin numbers, stores mux function numbers, and parses the referenced generic pinconf node.

Pinmux requests call `rockchip_pmx_set()`, which iterates every pin in a selected group and calls `rockchip_set_mux()`. That function validates GPIO-only/unrouted cases, picks the correct regmap, computes register/bit/mask based on mux width and recalculation tables, optionally writes mux-route registers, then writes the mux value with Rockchip write-mask semantics. If a multi-pin group fails partway, already-programmed pins are reverted to GPIO.

Pinconf requests call `rockchip_pinconf_set()` and `rockchip_pinconf_get()`. Pull, drive strength, and schmitt operations delegate to SoC-specific register calculators. `PIN_CONFIG_LEVEL` and `PIN_CONFIG_INPUT_ENABLE` force GPIO muxing and use the GPIO bank chip; if the bank GPIO driver is not ready, the request is queued in the bank's deferred list.

Suspend forces the pinctrl state to sleep. RK3288 has a special save/restore path for `GPIO6_C6` because mask ROM can alter that mux across resume.

## Dependencies

- Depends on the local `pinctrl-rockchip.h` for shared structs, pin constants, and SoC type enums.
- Depends on pinctrl core, generic pinconf parsing, OF helpers, platform bus, regmap, syscon, GPIO-bank child devices, clocks/IRQs indirectly through the shared bank structures, and Rockchip register conventions.
- GPIO-bank operation implementation is intentionally split: this file registers child bank devices, while bank fields in `struct rockchip_pin_bank` are consumed by the companion Rockchip GPIO support.
- Register access may target GRF, PMU, IOC1, per-bank pull regmap, or direct MMIO regmap depending on SoC and bank metadata.

## Integration Points

- OF compatible matching maps many `rockchip,*-pinctrl` compatibles to the matching `rockchip_pin_ctrl`.
- Child nodes compatible with `"rockchip,gpio-bank"` or `"rockchip,rk3188-gpio-bank0"` are skipped during pin function parsing and later populated as child devices.
- Pinctrl maps are generated from group nodes: parent node name becomes the function name, child node name becomes the group name, and each pin gets a configs map from parsed generic pinconf data.
- GPIO consumers request GPIO mode through `rockchip_pmx_gpio_request_enable()`, which muxes the target pin to `RK_FUNC_GPIO`.
- Power management integrates with pinctrl core sleep/default state forcing.

## Risks

- SoC-specific register calculators are dense and heavily offset-driven. A wrong bank flag, offset, or mux width in a static table can silently program unrelated IOC/GRF bits.
- Multiple special cases exist for RK3506, RK3576, RK3588, RV1103B, and old RK3188 bindings, increasing regression risk when refactoring common mux or register-address code.
- `rockchip_pinctrl_parse_functions()` uses a static `grp_index`, which is unusual for parse state. It relies on probe-time behavior and would be fragile if parsing were ever repeated for multiple controllers in one lifetime.
- Deferred GPIO output/input pinconf depends on the GPIO bank later consuming `deferred_pins`; mismatches between pinctrl and GPIO-bank lifecycles can leave requested electrical state unapplied.
- Some error checks compare return values against `RK_FUNC_GPIO` after calling `rockchip_set_mux()`, but `rockchip_set_mux()` returns `0` on success, making those paths look suspicious and worth targeted review.

## Test/Build Signals

- Build coverage needs the Rockchip pinctrl driver plus OF, regmap, syscon, and pinctrl generic config support.
- Probe validation should confirm GRF/resource mapping, optional PMU/IOC1 lookup, successful pinctrl registration, and successful child GPIO-bank population.
- DT tests should cover valid and malformed `rockchip,pins` tuple lengths, missing phandle config nodes, GPIO-bank children being skipped as functions, and multiple function/group nodes.
- Hardware or emulated regmap tests should exercise mux set/get, route writes, recalculated mux entries, pull/drive/schmitt set/get for representative SoCs, GPIO request muxing, suspend/resume, and deferred GPIO-level/input configuration.

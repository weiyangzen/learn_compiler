# Research: sources/linux/drivers/pinctrl/pinctrl-rockchip.h

## Purpose

`pinctrl-rockchip.h` is the shared private header for the Rockchip pinctrl implementation. It defines global GPIO pin number constants, SoC type identifiers, register metadata structures, per-bank runtime state, mux route/recalculation data, parsed pin group/function structures, and the top-level controller state used by `pinctrl-rockchip.c` and companion Rockchip GPIO code.

The header is not a public device-tree binding header. It is an internal contract for the Rockchip pinctrl driver family.

## Important APIs/Data Structures

- `RK_GPIO0_A0` through `RK_GPIO4_D7` define contiguous global pin numbers for up to five 32-pin banks, arranged by bank and A/B/C/D octets.
- `enum rockchip_pinctrl_type` enumerates supported controller families, including PX30, RV1103B/RV1108/RV1126, RK2928, RK3066B, RK3128, RK3188, RK3288, RK3308, RK3328, RK3368, RK3399, RK3506, RK3528, RK3562, RK3568, RK3576, and RK3588.
- `struct rockchip_gpio_regs` names register offsets used by GPIO bank logic, including data, direction, interrupt, debounce, EOI, external port, and version registers.
- `struct rockchip_iomux`, `enum rockchip_pin_drv_type`, `enum rockchip_pin_pull_type`, and `struct rockchip_drv` describe mux width/source flags and electrical variant metadata for each bank octet.
- `struct rockchip_pin_bank` is the central per-bank state shared between pinctrl and GPIO. It includes MMIO/regmap resources, clocks, IRQ domain, `gpio_chip`, `pinctrl_gpio_range`, spinlock, GPIO register layout, recalculated/route masks, and deferred pin configuration list.
- `struct rockchip_pin_ctrl` describes a whole SoC: banks, total bank count, SoC label/type, base register offsets, mux recalculation and route tables, and callback pointers for pull/drive/schmitt address calculation.
- `struct rockchip_pin_group`, `struct rockchip_pmx_func`, and `struct rockchip_pinctrl` hold parsed pinctrl groups, functions, and runtime controller state.

## Control Flow

This file has no executable control flow. Its definitions shape the control flow in `pinctrl-rockchip.c`: probe selects a `rockchip_pin_ctrl`, initializes every `rockchip_pin_bank`, parses DT into `rockchip_pin_group`/`rockchip_pmx_func`, and later uses callback pointers and bank metadata to calculate register writes for mux and pinconf operations.

The deferred configuration path is also defined here: `struct rockchip_pin_deferred` stores pin, generic pin config parameter, and argument records that can be queued while a GPIO bank is not ready.

## Dependencies

- Assumes kernel types and subsystems used by the including C files: `struct device`, `struct regmap`, `struct clk`, `struct irq_domain`, `struct gpio_chip`, `struct pinctrl_gpio_range`, `raw_spinlock_t`, `struct list_head`, `struct mutex`, and generic pin config enums.
- The header declares `enum pin_config_param` rather than including the full pinconf generic header directly at that point, keeping the shared structs lightweight.
- Depends on Rockchip naming conventions where pins are grouped into banks and A/B/C/D octets of eight pins.

## Integration Points

- `pinctrl-rockchip.c` fills and consumes all major structs in this header.
- Rockchip GPIO-bank implementation uses `struct rockchip_pin_bank` fields for GPIO chip registration, interrupt handling, deferred pinconf completion, and bank register access.
- Device-tree compatible data in the main driver points at `struct rockchip_pin_ctrl` instances whose layout is defined here.
- Generic pinctrl and gpiolib interfaces see only the derived descriptors/ranges; this header is the private bridge between those kernel APIs and Rockchip register geometry.

## Risks

- The global pin defines stop at GPIO4, but some older SoCs in the C file have more banks. Code that assumes the macros cover every possible bank would be incomplete.
- `struct rockchip_pin_bank` is shared mutable state across pinctrl, GPIO, IRQ, and PM paths, so field ownership must stay clear when changing initialization order or adding members.
- The callback fields in `struct rockchip_pin_ctrl` are optional. Callers must continue checking for `NULL` before supporting drive strength or schmitt settings.
- Register layout comments and field names are relied on for maintainability; stale comments would make SoC table review error-prone.

## Test/Build Signals

- Header correctness is validated by compiling `pinctrl-rockchip.c` and the companion Rockchip GPIO-bank code that includes it.
- ABI-like private contract checks should focus on struct member availability, enum values matching SoC tables, and pin bank initialization compiling across all enabled Rockchip variants.
- Runtime signals are indirect: correct pin names, bank pin bases, GPIO ranges, IRQ domains, and pinconf behavior all depend on these definitions being interpreted consistently.

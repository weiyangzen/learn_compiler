# Research: sources/linux/drivers/pinctrl/sunxi/pinctrl-sunxi.h

## Purpose
This header defines the shared sunXi pinctrl contract used by the common driver and SoC-specific pin description files. It provides bank numbering, register layout constants, descriptor structures, pin/function construction macros, IRQ register offset helpers, and common init prototypes.

## Important APIs/Data Structures
Bank base macros (`PA_BASE` through `PN_BASE`) encode 32-pin bank numbering. Register constants describe standard and D1/new-layout bank strides, mux/data/drive/pull offsets, IRQ config/control/status/debounce offsets, and power/bias registers.

`enum sunxi_desc_bias_voltage` describes how a SoC programs IO bias voltage: no support, group config registers, PIO power mode select, or power mode select plus control.

Descriptor structures separate static SoC data from runtime state: `struct sunxi_desc_function`, `struct sunxi_desc_pin`, `struct sunxi_pinctrl_desc`, `struct sunxi_pinctrl_function`, `struct sunxi_pinctrl_group`, `struct sunxi_pinctrl_regulator`, and `struct sunxi_pinctrl`.

Macros such as `SUNXI_PINCTRL_PIN`, `SUNXI_PIN`, `SUNXI_PIN_VARIANT`, `SUNXI_FUNCTION`, `SUNXI_FUNCTION_VARIANT`, `SUNXI_FUNCTION_IRQ`, and `SUNXI_FUNCTION_IRQ_BANK` are the compact DSL used by per-SoC pin tables.

Inline helpers compute hardware IRQ bank remapping and register/bit offsets for config, control, debounce, status, and group-config registers.

## Control Flow
The header itself has no executable probe flow, but it controls how the C implementation calculates addresses and interprets descriptors. SoC files build a `struct sunxi_pinctrl_desc` from `SUNXI_PIN*` and `SUNXI_FUNCTION*` macros, then call `sunxi_pinctrl_init()` or `sunxi_pinctrl_init_with_flags()`.

At runtime, the common driver uses descriptor flags and constants from this header to select standard vs D1 layout, extended Bank K placement, eleven-bank power register placement, IRQ bank remapping, and IO bias programming mode.

## Dependencies
The header includes Linux kernel and spinlock definitions and expects pinctrl pin descriptors, regulators, refcounts, irq domains, raw spinlocks, and platform-device declarations to be available through surrounding includes and forward declarations in users.

It is tightly coupled to `pinctrl-sunxi.c` and to SoC-specific files under the same sunxi pinctrl directory. It also declares `sunxi_pinctrl_dt_table_init()`, integrating with the dynamic DT-table builder in the same subsystem.

## Integration Points
`sunxi_pinctrl_init_with_flags()` and the `sunxi_pinctrl_init()` wrapper are the primary integration API for SoC drivers. `sunxi_pinctrl_dt_table_init()` is the integration point for table construction from device tree bank metadata.

IRQ helper functions are consumed by the common IRQ chip/domain implementation. The descriptor macros are consumed by all static sunXi SoC pin tables.

## Risks
The constants in this header encode hardware ABI. Any off-by-one bank base, field width, register offset, or IRQ-bank mapping directly corrupts register access.

The pin/function macro DSL uses compound literals terminated by a zeroed sentinel. Missing or malformed sentinels would break runtime iteration.

`SUNXI_PINCTRL_MAX_BANKS` and the runtime regulator array size must stay compatible with supported controllers. New controllers with more banks need coordinated updates.

## Test/Build Signals
Build validation comes from compiling SoC pin tables that use the macros and from common-driver users resolving `sunxi_pinctrl_init_with_flags()` and `sunxi_pinctrl_dt_table_init()`.

Runtime validation is indirect: correct GPIO numbering, mux selection, IRQ register addressing, debounce programming, and IO bias writes all depend on these definitions.

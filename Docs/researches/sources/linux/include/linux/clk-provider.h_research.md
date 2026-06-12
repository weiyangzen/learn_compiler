# Research: sources/linux/include/linux/clk-provider.h

## Purpose
This header is the provider-facing side of the Linux common clock framework. It defines how hardware clock implementations describe capabilities, register clock nodes, expose parent relationships, and plug callbacks into the common `clk_*` consumer API.

## Important APIs/Data Structures
Core structures are `struct clk_hw`, `struct clk_init_data`, `struct clk_ops`, `struct clk_rate_request`, `struct clk_parent_data`, and `struct clk_duty`. Basic provider types include `clk_fixed_rate`, `clk_gate`, `clk_divider`, `clk_mux`, `clk_fixed_factor`, `clk_fractional_divider`, `clk_multiplier`, and `clk_composite`. Registration helpers cover raw, `devm_`, and OF-backed variants for each type. Framework flags such as `CLK_SET_RATE_PARENT`, `CLK_IS_CRITICAL`, and `CLK_OPS_PARENT_ENABLE` encode common clock behavior.

## Control Flow
Providers embed `struct clk_hw` in hardware-specific structures, fill `clk_init_data`, and call `clk_hw_register()` or a type-specific registration helper. The framework then invokes `clk_ops` callbacks for prepare/enable, parent selection, rate calculation, rate programming, phase, duty cycle, context save/restore, and debugfs setup. Helper functions such as divider and mux rate determination translate framework requests into hardware register values.

## Dependencies
The header includes OF clock definitions and relies on kernel types such as `device`, `device_node`, `spinlock_t`, `dentry`, `__iomem`, `BIT`, and error-pointer conventions.

## Integration Points
It connects platform clock drivers to the common clock core, device tree providers through `of_clk_add_provider()` and `of_clk_add_hw_provider()`, and consumers through `clk_hw_get_clk()` or standard `clk_get()` lookup paths. `CLK_OF_DECLARE` and `CLK_OF_DECLARE_DRIVER` support early clock provider registration.

## Risks
Provider callbacks have strict context requirements: prepare paths may sleep, enable paths must not. Parent descriptors are mutually exclusive among names, `clk_hw` pointers, and `clk_parent_data`. Incorrect divider/mux flags can silently program the wrong register value. Critical clocks and unused-clock handling can affect boot and suspend stability.

## Test/Build Signals
Compilation depends on `CONFIG_COMMON_CLK` and `CONFIG_OF` for full provider support. Useful build signals are clock driver compile coverage, unresolved `clk_ops` symbols, OF provider registration failures, and runtime clock summary/debugfs output showing expected parents, rates, and enable counts.

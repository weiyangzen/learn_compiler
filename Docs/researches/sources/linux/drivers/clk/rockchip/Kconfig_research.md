# Research: sources/linux/drivers/clk/rockchip/Kconfig

## Purpose

This file defines the Rockchip clock-controller Kconfig menu. It gates the common Rockchip clock framework and then exposes one boolean per supported Rockchip SoC family so the appropriate SoC-specific clock drivers can be built.

## Important APIs/Data Structures

- `config COMMON_CLK_ROCKCHIP` is the root switch for Rockchip common clock support. It depends on `ARCH_ROCKCHIP` and defaults to that architecture.
- Each `config CLK_<SOC>` symbol, such as `CLK_RK3399` or `CLK_RK3588`, is a separate per-SoC enable used later by the Makefile and source conditionals.
- The file is declarative rather than procedural; its “API” is the set of Kconfig symbols exported to the rest of the kernel build.

## Control Flow

- If `COMMON_CLK_ROCKCHIP` is disabled, the entire block inside `if COMMON_CLK_ROCKCHIP` is skipped and none of the SoC-specific symbols are offered.
- Once common support is enabled, each SoC option becomes available with architecture or `COMPILE_TEST` constraints that decide whether it can be selected on the current build target.
- The selected symbols feed into the Rockchip clock Makefile and into compile-time `#ifdef CONFIG_CLK_*` blocks elsewhere in the driver set.

## Dependencies

- Kconfig infrastructure itself.
- `ARCH_ROCKCHIP`, `ARM`, `ARM64`, and `COMPILE_TEST` architecture symbols defined elsewhere in the kernel configuration system.
- The Rockchip clock Makefile and driver source files that consume these symbols.

## Integration Points

- `COMMON_CLK_ROCKCHIP` controls whether the shared helper objects such as `clk-pll.o`, `clk-cpu.o`, and `clk-ddr.o` are linked.
- Each per-SoC symbol drives one or more SoC-specific object files in `drivers/clk/rockchip/Makefile`.
- The architecture-specific dependency lines separate 32-bit ARM, 64-bit ARM, and cross-build test scenarios.

## Risks

- Every SoC option defaults to `y` once visible, so unintended enablement is easy when `COMPILE_TEST` is active; compile coverage improves, but build noise and dependency breakage can spread quickly.
- This file does not express fine-grained dependencies on optional subsystems used by specific helpers. Those dependencies must be carried elsewhere or handled in code.
- Missing a new SoC symbol here means the corresponding source can exist in the tree but never be selectable.

## Test/Build Signals

- Build signal: enabling `COMMON_CLK_ROCKCHIP` should pull in the shared Rockchip clock objects from the Makefile.
- Coverage signal: `COMPILE_TEST` allows most SoC options to build on non-Rockchip hosts, which is an explicit mechanism for catching compile regressions.
- Integration signal: selecting a `CLK_<SOC>` symbol should result in the corresponding SoC object file being linked by the Rockchip Makefile.

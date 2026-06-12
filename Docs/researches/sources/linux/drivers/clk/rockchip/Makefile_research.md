# Research: sources/linux/drivers/clk/rockchip/Makefile

## Purpose

This Makefile defines how the Rockchip clock subsystem is assembled. It collects the shared Rockchip helper objects into `clk-rockchip.o` and conditionally links SoC-specific clock and reset driver objects based on the Kconfig symbols from `Kconfig`.

## Important APIs/Data Structures

- `obj-$(CONFIG_COMMON_CLK_ROCKCHIP) += clk-rockchip.o` is the root link rule for the shared Rockchip clock library object.
- `clk-rockchip-y += ...` lines enumerate the common helper implementation units: `clk.o`, `clk-pll.o`, `clk-cpu.o`, `clk-gate-grf.o`, `clk-half-divider.o`, `clk-inverter.o`, `clk-mmc-phase.o`, `clk-muxgrf.o`, `clk-ddr.o`, and `gate-link.o`.
- `clk-rockchip-$(CONFIG_RESET_CONTROLLER) += softrst.o` conditionally folds reset support into the common object when the generic reset framework is enabled.
- Each `obj-$(CONFIG_CLK_<SOC>) += ...` line maps a per-SoC config symbol to one or more SoC-specific implementation files.

## Control Flow

- When `CONFIG_COMMON_CLK_ROCKCHIP=y`, Kbuild first composes `clk-rockchip.o` from the listed common helper objects.
- If `CONFIG_RESET_CONTROLLER=y`, `softrst.o` is added to that same composite object.
- Separately, each enabled `CONFIG_CLK_<SOC>` symbol pulls in its SoC-specific clock file, and for several newer SoCs also a dedicated reset file such as `rst-rk3528.o`.
- The Makefile therefore establishes a two-layer build: shared helpers are always linked once under common support, while SoC frontends are selected individually.

## Dependencies

- Kbuild syntax and evaluation rules.
- Kconfig symbols defined in `drivers/clk/rockchip/Kconfig`.
- The actual source files listed in this directory, including both common helpers and SoC-specific drivers.

## Integration Points

- The common helper files in this work item are linked only because this Makefile adds them to `clk-rockchip-y`.
- SoC-specific clock frontends depend on the helper implementations being present in `clk-rockchip.o`.
- Reset support integrates both through the generic `softrst.o` helper and through per-SoC reset files for some platforms.

## Risks

- Build wiring is easy to desynchronize from Kconfig. Adding a new config symbol without a Makefile entry, or vice versa, leaves dead or unreachable code.
- Shared helper linkage is centralized here; removing one helper from `clk-rockchip-y` can cause widespread undefined references in SoC drivers.
- Per-SoC reset objects are manually paired with clock objects. A wrong pairing can compile but break runtime reset registration.

## Test/Build Signals

- Build signal: enabling `CONFIG_COMMON_CLK_ROCKCHIP` should link every helper listed in `clk-rockchip-y` into `clk-rockchip.o`.
- Variant signal: toggling a `CONFIG_CLK_<SOC>` symbol should add or remove only the matching SoC object lines from the final build.
- Reset signal: `CONFIG_RESET_CONTROLLER` should add `softrst.o`, while SoC configs like `CONFIG_CLK_RK3506` should also link their dedicated `rst-*.o` companions.

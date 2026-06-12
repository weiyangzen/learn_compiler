# Research: sources/linux/drivers/pinctrl/qcom/pinctrl-sdm660-lpass-lpi.c

## Purpose

This file describes the SDM660 LPASS LPI pin controller. It covers the low-power audio GPIO block used for PDM, DMIC, MCLK, and comparator receive signals, with variant metadata consumed by the shared LPASS LPI pinctrl core.

## Important APIs and Data Structures

- `enum lpass_lpi_functions` defines mux IDs for `comp_rx`, DMIC clock/data pairs, `mclk0`, PDM transmit/clock/receive/sync, GPIO, and the placeholder mux.
- `sdm660_lpi_pinctrl_pins` declares 32 LPI pins, `gpio0` through `gpio31`.
- Per-function `*_groups` arrays list the GPIO group names each function supports.
- `sdm660_lpi_pinctrl_groups` uses `LPI_PINGROUP_OFFSET()` for every pin. Each entry provides a predefined register offset, with most functional pins located from offsets `0x8000` through `0xa010`.
- `sdm660_lpi_pinctrl_functions` exposes the function list to the common LPI core.
- `sdm660_lpi_pinctrl_data` sets pins, groups, functions, and flags. The flags are `LPI_FLAG_SLEW_RATE_SAME_REG` and `LPI_FLAG_USE_PREDEFINED_PIN_OFFSET`.

## Control Flow

The module registers `sdm660_lpi_pinctrl_driver` through `module_platform_driver()`. The OF match table binds `qcom,sdm660-lpass-lpi-pinctrl` and provides `sdm660_lpi_pinctrl_data`. Probe and remove are the shared `lpi_pinctrl_probe` and `lpi_pinctrl_remove` functions, so local control flow is limited to matching and passing variant data.

## Dependencies

The file includes kernel, module, OF, platform-device, and pinctrl headers. Its main implementation dependency is `pinctrl-lpass-lpi.h`, which supplies the LPI data structures, macros, flags, and shared driver callbacks.

## Integration Points

- Device Tree compatible: `qcom,sdm660-lpass-lpi-pinctrl`.
- Platform driver name: `qcom-sdm660-lpass-lpi-pinctrl`.
- Audio subsystem DT pinctrl states integrate through function and group names such as `pdm_rx`, `pdm_sync`, `dmic1_clk`, and `mclk0`.
- The predefined offsets integrate this variant with an LPASS LPI register map that is not a simple sequential layout.

## Risks

- The file explicitly says it is based on limited downstream information and asks for schematic verification, so hardware confidence is lower than for many upstream-derived tables.
- `LPI_FLAG_USE_PREDEFINED_PIN_OFFSET` makes each offset authoritative; a typo can point configuration at an unrelated register.
- Several early GPIOs have no mux functions but still need valid pin entries and offsets for GPIO behavior.
- Function group names must remain synchronized with `LPI_FUNCTION()` entries for pinmux lookup to work.

## Test and Build Signals

The module has OF device-table metadata, author/description/license metadata, and `module_platform_driver()` registration. Build validation should catch missing macro symbols and broken function/group references. Runtime signals include probe of `qcom,sdm660-lpass-lpi-pinctrl`, pinctrl enumeration of 32 pins, GPIO tests on non-audio pins, and audio pinmux validation for PDM, DMIC, comparator receive, and MCLK routes.

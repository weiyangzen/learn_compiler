# Research: sources/linux/drivers/pinctrl/qcom/pinctrl-sm8150.c

## Purpose

This file is the Qualcomm SM8150 pinctrl/TLMM hardware description for the common MSM pinctrl driver. It enumerates SM8150 pins, mux functions, pin groups, tile placement, SDC/QDSD and UFS special groups, and PDC wake IRQ mappings.

## Important APIs/data structures

- `sm8150_tiles` defines four TLMM tiles: `north`, `south`, `east`, and `west`.
- `sm8150_pins` lists 176 GPIO-capable pins plus special pins for UFS reset and SDC2.
- `enum sm8150_functions` defines all mux selectors used by the generated `msm_mux_*` constants.
- `sm8150_functions` is the `struct pinfunction` array consumed by the common pinmux layer.
- `sm8150_groups` contains `struct msm_pingroup` entries for GPIOs and special groups. GPIO entries are tiled and have the normal MSM register-bit layout; SDC and UFS entries disable unsupported mux/IRQ fields.
- `sm8150_pdc_map` maps wake-capable GPIOs to PDC interrupt lines.
- `sm8150_pinctrl` is the SoC descriptor passed to `msm_pinctrl_probe`; it includes `ngpios = 176`, tile metadata, wake map metadata, and `wakeirq_dual_edge_errata = true`.

## Control flow

`sm8150_pinctrl_init()` is registered with `arch_initcall` and registers the platform driver. OF matching on `qcom,sm8150-pinctrl` invokes `sm8150_pinctrl_probe()`, which delegates all setup to `msm_pinctrl_probe(pdev, &sm8150_pinctrl)`. The file has no independent runtime callbacks beyond init, exit, and probe.

The `PINGROUP` macro assigns a group name, pin array, ten mux slots, register offsets based on `0x1000 * id`, tile ID, and fixed bit positions for mux/pull/drive/GPIO/IRQ state. `SDC_QDSD_PINGROUP` and `UFS_RESET` encode special pads with custom control offsets and unavailable fields marked as `-1`.

## Dependencies

- Linux module, OF, and platform-driver APIs.
- `"pinctrl-msm.h"` for data types, mux macros, `msm_pinctrl_probe`, and shared pinctrl/GPIO/IRQ behavior.
- Device-tree compatible string `qcom,sm8150-pinctrl`.
- Device-tree resources matching the four tile names in `sm8150_tiles`.

## Integration points

- The file provides the pinctrl provider used by SM8150 board DTS files for QUP, QSPI, TSIF, CCI, camera MCLK, PCIe, EMAC/RGMII, USB, display, audio, UIM, QDSS, SDC, and UFS reset pin states.
- Wake-capable GPIOs integrate with the PDC through `sm8150_pdc_map`.
- `wakeirq_dual_edge_errata = true` changes shared wake handling for dual-edge wake sources.
- Storage special groups allow SDC2 and UFS reset pads to be configured through pinctrl while avoiding normal GPIO IRQ assumptions.

## Risks

- The SM8150 table contains many peripheral aliases and debug/test functions. Incorrect mux ordering in any `PINGROUP` changes the numerical mux value written to hardware.
- Tile assignment is required for correct register access. A tile mistake can produce hard-to-debug pin state failures even when the group name is correct.
- `ngpios = 176` excludes special pins after the GPIO range; callers must not expect SDC/UFS pins to be normal GPIO lines.
- Wake IRQ and dual-edge errata behavior need hardware validation because compile tests cannot prove PDC wiring.

## Test/build signals

- Build coverage should catch syntax, missing macro, and missing mux-function errors.
- Boot tests should confirm binding to `qcom,sm8150-pinctrl` and successful registration of pinctrl and GPIO chip resources.
- Peripheral smoke tests should exercise representative groups from each tile and the special SDC/UFS groups.
- Suspend/resume testing should verify PDC wake lines, especially dual-edge wake sources.

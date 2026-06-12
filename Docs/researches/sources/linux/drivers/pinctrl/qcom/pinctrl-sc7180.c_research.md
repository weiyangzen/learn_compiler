# Research: sources/linux/drivers/pinctrl/qcom/pinctrl-sc7180.c

## Purpose

`pinctrl-sc7180.c` supplies the Qualcomm SC7180 TLMM data for the shared `pinctrl-msm` driver. It describes GPIOs, UFS reset, SDC pads, mux functions, tile placement, PDC wake interrupt routing, and a wakeirq dual-edge erratum flag.

## Important APIs/Data Structures

- `sc7180_tiles[]` names the TLMM register tiles: north, south, and west. The local enum assigns tile indexes.
- `PINGROUP()` creates ten-function GPIO groups and records each GPIO's tile, register offsets, mux/pull/drive fields, GPIO bits, and interrupt bits.
- `SDC_QDSD_PINGROUP()` and `UFS_RESET()` model nonstandard storage-related groups on the south tile.
- `sc7180_pins[]` lists GPIOs plus UFS and SDC pins.
- `sc7180_functions[]` exposes mux functions through `MSM_PIN_FUNCTION()` and `MSM_GPIO_PIN_FUNCTION()`.
- `sc7180_groups[]` maps every group to its tile, register offsets, and allowed mux choices.
- `sc7180_pdc_map[]` maps selected GPIOs to PDC wake IRQs.
- `sc7180_pinctrl` sets `ngpios = 120`, supplies tile metadata, supplies the wakeirq map, and sets `wakeirq_dual_edge_errata = true`.

## Control Flow

The module registers its platform driver at `arch_initcall()`. An OF node with compatible `qcom,sc7180-pinctrl` calls `sc7180_pinctrl_probe()`, which passes `sc7180_pinctrl` to `msm_pinctrl_probe()`. Runtime operations are handled by the shared core, with this file's tile metadata used for register access and its erratum flag used by wakeirq handling.

## Dependencies

- Linux module, OF, and platform-device APIs.
- `pinctrl-msm.h` common Qualcomm TLMM code.
- Device-tree compatible `qcom,sc7180-pinctrl`.
- `msm_pinctrl_dev_pm_ops`, referenced in the platform driver for power-management integration.
- SC7180 tile/register layout and PDC wake IRQ numbering.

## Integration Points

- Device tree consumes group/function names for peripheral pinctrl states.
- Tile metadata integrates with the common Qualcomm pinctrl core where register resources may be split by TLMM tile.
- PDC wake integration uses `sc7180_pdc_map[]`, with `wakeirq_dual_edge_errata` enabling special handling for affected dual-edge wake IRQ behavior.
- UFS and SDC groups support storage pad configuration outside the normal GPIO range.

## Risks

- Tile assignment is a key part of register addressing. A wrong `NORTH`, `SOUTH`, or `WEST` value can direct the common core at the wrong mapped register window.
- The dual-edge wakeirq erratum flag is SoC-specific; removing it could regress wake behavior, while applying it to the wrong SoC would also be suspect.
- `ngpios = 120` must exclude UFS/SDC special groups beginning at index 119 as appropriate for GPIO exposure.
- Function names include mixed-case and underscore-prefixed entries such as `_V_GPIO`; device-tree consumers depend on exact generated names.

## Test/Build Signals

- Build the SC7180 pinctrl object and ensure the `MODULE_DEVICE_TABLE()` and PM ops references resolve.
- Runtime checks include probe from `qcom,sc7180-pinctrl`, correct debugfs tile/group/function visibility, GPIO operations for normal GPIOs, pinctrl state application for storage and peripheral devices, suspend/resume wake testing, and dual-edge wake IRQ behavior on mapped pins.
- Static review should verify group tile assignments and that UFS/SDC groups use south-tile special macros.

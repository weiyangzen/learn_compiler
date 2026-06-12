# Research: sources/linux/drivers/pinctrl/mediatek/pinctrl-paris.h

## Purpose

This header is the public interface and descriptor macro layer for the MediaTek Paris pinctrl common driver. It imports the Linux pinctrl/pinmux/pinconf APIs, MediaTek EINT/common-v2 definitions, provides macros used by SoC pin tables, and declares the common probe, debug helper, and PM operations.

## Important APIs/Data Structures

- `MTK_RANGE(...)`: wraps a register range array with `.range` and `.nranges` fields.
- `MTK_EINT_FUNCTION(...)`: initializes a pin's EINT mux selector and EINT number.
- `MTK_FUNCTION(...)`: initializes a mux value/name pair.
- `MTK_PIN(...)`: initializes `struct mtk_pin_desc` with pin number, name, EINT descriptor, drive group, and a sentinel-terminated function descriptor array.
- `MTK_EINT_PIN(...)`: initializes `struct mtk_eint_pin` records for interrupt instance/index/debounce data.
- `PINCTRL_PIN_GROUP(...)`: constructs a pinctrl group with associated function data.
- `mtk_paris_pinctrl_probe()`: common probe entry for SoC drivers.
- `mtk_pctrl_show_one_pin()`: exported debug formatting helper.
- `mtk_paris_pinctrl_pm_ops`: exported sleep PM operations for EINT suspend/resume.

## Control Flow

The header itself has no control flow. Its macros generate static SoC data that `pinctrl-paris.c` consumes during probe and later pinctrl operations. The generated `.funcs` array is explicitly sentinel-terminated by `MTK_PIN`, enabling runtime iteration until `func->name` is NULL.

## Dependencies

- Linux headers for IO, OF/platform devices, and pinctrl subsystems.
- Local pinctrl core internals: `../core.h`, `../pinconf.h`, `../pinctrl-utils.h`, and `../pinmux.h`.
- MediaTek local headers `mtk-eint.h` and `pinctrl-mtk-common-v2.h`.

## Integration Points

- Included by Paris SoC pin-table headers such as MT8195 and MT8196.
- Included by `pinctrl-paris.c` for API declarations and shared macros.
- SoC platform drivers use the declared probe and PM ops when registering their `platform_driver`.

## Risks

- `MTK_PIN` creates a compound-literal function array; it is intended for static descriptor initializers and should not be used where lifetime expectations differ.
- The macros encode assumptions that each pin's function list is sentinel-terminated and that drive group IDs match common-v2 helpers.
- Because this header includes several pinctrl core internal headers, API drift in the pinctrl subsystem can affect all Paris drivers.
- Incorrect macro use in generated SoC tables can compile while still producing invalid mux or EINT behavior.

## Test/Build Signals

- Build Paris SoC drivers that include this header and verify no initializer/type warnings.
- Runtime validation is indirect through successful Paris probe, pinmux validation, GPIO registration, EINT setup, and debug display.
- Adding new SoC tables should include compile checks for `MTK_PIN`, `MTK_EINT_PIN`, and `MTK_RANGE` usage.

# Research: sources/linux/drivers/pinctrl/qcom/pinctrl-glymur.c

## Purpose
This file provides TLMM pinctrl data for QTI Glymur-family hardware, including a Mahua variant that shares pins/groups/functions but uses a different PDC wake IRQ map. It describes GPIO, SDC/QDSD, UFS reset, eGPIO, mux, and interrupt register layout for the shared MSM pinctrl core.

## Important APIs/Data Structures
- `PINGROUP` defines 12-slot GPIO groups with GPIO mode, alternate muxes, and eGPIO mode, using `REG_SIZE * id` register spacing.
- `SDC_QDSD_PINGROUP` and `UFS_RESET` define nonstandard control groups for SDC2/QDSD pins and UFS reset.
- `glymur_pins` covers GPIO pins plus UFS reset and SDC2 special pins.
- `glymur_functions`, `gpio_groups`, many function group arrays, and `glymur_groups` provide the mux model.
- `glymur_pdc_map` and `mahua_pdc_map` map GPIOs to PDC wake IRQs for two compatible variants.
- `glymur_tlmm` and `mahua_tlmm` are separate `struct msm_pinctrl_soc_data` instances selected at probe time.

## Control Flow
- The platform driver registers from `glymur_tlmm_init()` at `arch_initcall` time.
- OF matching supports `qcom,glymur-tlmm` and `qcom,mahua-tlmm`, each with `.data` pointing to the proper SoC descriptor.
- `glymur_tlmm_probe()` calls `of_device_get_match_data()` and fails with `-ENODEV` if no match data is present.
- Probe passes the selected descriptor to `msm_pinctrl_probe()`.
- Exit unregisters the platform driver through `module_exit`.

## Dependencies
- Includes Linux module, OF, OF-device, platform-device, and pinctrl headers.
- Depends on `pinctrl-msm.h` for the Qualcomm data structures, wake IRQ handling, eGPIO fields, and shared TLMM implementation.
- Depends on the device-tree compatible string to select the correct wake map.

## Integration Points
- Built by `CONFIG_PINCTRL_GLYMUR`.
- Device trees bind through `qcom,glymur-tlmm` or `qcom,mahua-tlmm`.
- Provides mux integration for QUP0-QUP3 serial engines, I3C, QSPI, SDC4, PCIe, USB, eUSB, camera CCI/MCLK, display/eDP, QDSS, audio I2S, PMIC/control signals, and eGPIO-capable pins.
- The two variant descriptors share `.pins`, `.functions`, and `.groups` but expose different `.wakeirq_map` data.

## Risks
- Variant selection is data-driven through OF match data; omitting `.data` or using the wrong compatible loses or misapplies the wake map.
- `.ngpios = 251` excludes UFS reset and SDC2 special pins even though they are present in `glymur_groups`; GPIO users must not address those as normal GPIOs.
- The eGPIO slot is fixed at function index 11; errors in group definitions or `.egpio_func` can make eGPIO-capable pads unusable.
- Register offsets for UFS reset and SDC2 are absolute special values, unlike normal per-GPIO offsets, so they are easy to break during table edits.

## Test/Build Signals
- Build signal: `CONFIG_PINCTRL_GLYMUR` should compile this driver and require the shared MSM core.
- Probe signal: both `qcom,glymur-tlmm` and `qcom,mahua-tlmm` should bind and choose non-null match data.
- Runtime signal: pinctrl states referencing QUP, QSPI, PCIe, USB, eDP/display, SDC, audio, and QDSS groups should resolve.
- Suspend/resume signal: wake-capable GPIOs should map to the variant-specific PDC interrupt numbers, especially where `glymur_pdc_map` and `mahua_pdc_map` differ.

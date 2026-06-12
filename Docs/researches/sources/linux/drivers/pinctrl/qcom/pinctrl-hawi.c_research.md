# Research: sources/linux/drivers/pinctrl/qcom/pinctrl-hawi.c

## Purpose
This file describes the QTI Hawi TLMM pin controller to the shared MSM pinctrl core. It defines Hawi pin descriptors, mux functions, GPIO groups, SDC/QDSD and UFS reset special groups, eGPIO metadata, wake IRQ mapping, and platform-driver registration.

## Important APIs/Data Structures
- `REG_SIZE` and `PINGROUP` define normal GPIO register layout with `0x1000` spacing per GPIO.
- `PINGROUP` includes GPIO mode plus 11 mux slots, with the last slot used for eGPIO mode where present.
- `SDC_QDSD_PINGROUP` models SDC2/QDSD-style groups with pull and drive control only.
- `UFS_RESET` models the UFS reset line as an output-only group.
- `hawi_pins`, generated `gpioN_pins` arrays, `ufs_reset_pins`, `sdc2_*_pins`, `hawi_functions`, `hawi_groups`, and `hawi_pdc_map` form the static hardware description.
- `hawi_tlmm` passes `.ngpios = 227`, wake IRQ data, and `.egpio_func = 11` to the shared core.

## Control Flow
- `hawi_tlmm_init()` registers `hawi_tlmm_driver` during `arch_initcall`.
- A device tree node matching `qcom,hawi-tlmm` invokes `hawi_tlmm_probe()`.
- Probe calls `msm_pinctrl_probe(pdev, &hawi_tlmm)`.
- `hawi_tlmm_exit()` unregisters the platform driver on module exit.

## Dependencies
- Includes Linux module, OF, and platform-device headers.
- Depends on `pinctrl-msm.h` for all Qualcomm TLMM types and shared runtime behavior.
- Depends on the MSM core understanding eGPIO fields, wake IRQ maps, and special negative bit positions for unsupported operations.

## Integration Points
- Built when `CONFIG_PINCTRL_HAWI` is enabled in the Qualcomm pinctrl Makefile.
- Device-tree integration uses `compatible = "qcom,hawi-tlmm"`.
- Provides mux group names for QUP, I2C hub, I3C, camera CCI/MCLK, display sync, PCIe, QSPI, SDC4, USB, UIM, QDSS, audio, navigation, modem PPS, and other platform signals.
- Wake integration is through `hawi_pdc_map`, mapping selected GPIO lines to PDC interrupts.

## Risks
- The driver exposes 227 GPIO-capable pins while also defining UFS reset and SDC2 special groups; `.ngpios` must stay aligned with the first non-GPIO group.
- Hawi has many split serial-engine mux names such as `qup*_se*_01`, `qup*_se*_23`, and `_l3`; group mistakes can produce subtle peripheral routing failures.
- eGPIO-capable groups depend on the last mux slot and the `.egpio_func = 11` contract.
- Wake IRQ table errors affect low-power wake behavior and may not show in normal pinmux testing.

## Test/Build Signals
- Build signal: `CONFIG_PINCTRL_HAWI` should compile the driver and link with `pinctrl-msm.o`.
- Probe signal: `qcom,hawi-tlmm` should register 227 GPIOs plus special groups for UFS reset and SDC2.
- Runtime signal: pinctrl states for QUP, camera, display, USB, PCIe, QSPI, UIM, QDSS, and SDC functions should bind without unknown function/group errors.
- Power signal: GPIO wake tests should verify mappings in `hawi_pdc_map`.

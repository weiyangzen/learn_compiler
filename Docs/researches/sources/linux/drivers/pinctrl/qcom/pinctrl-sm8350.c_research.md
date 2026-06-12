# Research: sources/linux/drivers/pinctrl/qcom/pinctrl-sm8350.c

## Purpose

This file describes the Qualcomm SM8350 TLMM pin controller to the shared MSM pinctrl core. It defines the SoC's GPIO and special pins, mux functions, pin groups, storage-specific groups, PDC wake IRQ mapping, and platform-driver glue for `qcom,sm8350-tlmm`.

## Important APIs/data structures

- `sm8350_pins` declares 204 GPIO pins plus special UFS reset and SDC2 pins.
- `enum sm8350_functions` defines all mux selectors used by the SoC-specific function and group tables.
- `sm8350_functions` maps each public pinmux function to its legal group names.
- `sm8350_groups` is the main `struct msm_pingroup` table. GPIO entries use `PINGROUP`; SDC entries use `SDC_PINGROUP`; UFS reset uses `UFS_RESET`.
- `sm8350_pdc_map` maps selected GPIOs to PDC wake interrupt lines.
- `sm8350_tlmm` is the `struct msm_pinctrl_soc_data` passed to the common probe path, with `ngpios = 204` and wake IRQ map metadata.

## Control flow

`sm8350_tlmm_init()` runs as an `arch_initcall` and registers the platform driver. A device-tree node with compatible `qcom,sm8350-tlmm` matches the OF table and calls `sm8350_tlmm_probe()`. Probe delegates to `msm_pinctrl_probe(pdev, &sm8350_tlmm)`, so the common MSM code owns the operational pinctrl, GPIO, and interrupt callbacks.

The `PINGROUP` macro uses `REG_SIZE * id` to compute control, I/O, interrupt config, and interrupt status register offsets and assigns common mux, pull, drive, GPIO, and interrupt bit positions. The SM8350 file is not tile-based; all groups are described without `.tile` metadata. Special storage groups mark unsupported fields as `-1`.

## Dependencies

- Linux module, OF, and platform-device APIs.
- `"pinctrl-msm.h"` for MSM pinctrl data structures, generated mux macros, `PINCTRL_PINGROUP`, `MSM_PIN_FUNCTION`, wake IRQ support, and common probe.
- Device-tree compatible string `qcom,sm8350-tlmm`.
- Board DTS pinctrl states using the function and group names declared in this file.

## Integration points

- Client peripherals use the declared groups for QUP, QSPI, CCI/camera, DP/display, LPASS-related main TLMM pins, UIM, USB, PCIe clock request, QDSS, qlink, MPM/modem control, SDC, and UFS reset.
- Wake-capable GPIOs route through the PDC using `sm8350_pdc_map`.
- Storage pinctrl states depend on the SDC2 and UFS reset special groups.
- This file covers main TLMM; LPASS LPI pins for newer audio islands are handled by separate LPI pinctrl drivers when present.

## Risks

- SM8350 has a very large GPIO range and many modem/debug functions. A single wrong group string or mux slot can break board-specific pinctrl states without affecting unrelated pins.
- `ngpios = 204` means special pins begin after the normal GPIO range. The descriptor and group indices must stay aligned.
- Wake IRQ mappings must match PDC wiring; errors usually show up only in suspend/resume or wake-source tests.
- The file has no tile metadata, so any future conversion to a tiled resource model would need coordinated changes in both data and device tree.

## Test/build signals

- Kernel build coverage should catch table syntax errors, missing mux enum entries, and OF/module declaration problems.
- Boot tests should confirm binding to `qcom,sm8350-tlmm` and successful pinctrl/GPIO registration.
- Board-level pinctrl tests should include representative QUP, display, camera, USB, PCIe, QDSS, SDC, and UFS states.
- Suspend/resume tests should exercise wake GPIOs from `sm8350_pdc_map`.

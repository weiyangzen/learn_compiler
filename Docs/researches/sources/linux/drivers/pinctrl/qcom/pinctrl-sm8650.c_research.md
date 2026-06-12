# Research: sources/linux/drivers/pinctrl/qcom/pinctrl-sm8650.c

## Purpose
This file is the Qualcomm SM8650 TLMM pinctrl driver data. It describes the SM8650 top-level mode multiplexor to the generic MSM pinctrl core, including 211 GPIO lines, GPIO group register layout, eleven mux slots per normal group, wake interrupt mapping, EGPIO support, and special UFS reset and SDC2 groups. The only active logic registers a platform driver and calls `msm_pinctrl_probe()`.

## Important APIs and Data Structures
- `PINGROUP(id, f1, ... f10)` creates each normal `struct msm_pingroup`. Compared with SM8450/SM8550, it has GPIO plus ten mux alternatives, `.nfuncs = 11`, `egpio_func = 10`, and interrupt wakeup-present/wakeup-enable fields at bits 6 and 7 with interrupt target at bit 8.
- `SDC_QDSD_PINGROUP()` represents SDC2 groups with only pull and drive control.
- `UFS_RESET(pg_name, ctl, io)` represents UFS reset with separate control and I/O offsets, unlike older variants that derive `io_reg` from a single offset.
- `sm8650_pins[]`, `DECLARE_MSM_GPIO_PINS`, and special pin arrays define the pin namespace.
- `enum sm8650_functions`, per-function group arrays, and `sm8650_functions[]` expose the mux names to pinctrl consumers. The functions include common TLMM GPIO/EGPIO plus AOSS, test, camera, CCI/I3C, QUP, I2C hub, QSPI, SDC4, display sync, audio, USB, UIM, QDSS, PCIe, QLINK, WCN, GNSS, DDR/debug/test, and navigation-related routes.
- `sm8650_groups[]` maps pins 0-209 to mux selections, entry 210 to `ufs_reset`, and 211-213 to SDC2 clock/command/data.
- `sm8650_pdc_map[]` maps GPIOs to PDC wake IRQs.
- `sm8650_tlmm` passes all arrays and metadata to the shared core with `.ngpios = 211` and `.egpio_func = 10`.

## Control Flow
`sm8650_tlmm_init()` is run through `arch_initcall()` and registers `sm8650_tlmm_driver`. When OF creates a platform device compatible with `qcom,sm8650-tlmm`, `sm8650_tlmm_probe()` passes `sm8650_tlmm` to `msm_pinctrl_probe()`. The shared MSM pinctrl code uses the data for muxing, pinconf, GPIO, IRQ, and wake registration. Exit unregisters the platform driver.

## Dependencies
The file depends on Linux module, OF, and platform-device support plus the shared Qualcomm MSM pinctrl header. It requires generic support for `intr_wakeup_present_bit`, `intr_wakeup_enable_bit`, EGPIO fields, PDC wake maps, and UFS/SDC special pingroups.

## Integration Points
The device-tree compatible string is `qcom,sm8650-tlmm`. Pinctrl state users consume function names and group names declared in this file. Wake-capable GPIO integration occurs through the PDC map. Storage controllers depend on the UFS reset and SDC2 special groups. EGPIO integration uses the tenth mux alternative as the EGPIO mode where present.

## Risks
The SM8650 interrupt register layout differs from SM8450/SM8550 by using wakeup-present and wakeup-enable bits and moving the target bit to 8; copying older assumptions into this table would break interrupt routing or wake. The separate UFS control/I/O offsets must remain accurate. `ngpios = 211` must stay aligned with normal GPIO rows even though group entries extend through 213 for special pins. Function-slot ordering is hardware-visible and especially sensitive because EGPIO is slot 10.

## Test and Build Signals
Compilation should validate all generated `msm_mux_*` names and structure fields. The OF table should expose `qcom,sm8650-tlmm`. Runtime tests should verify probe, GPIO operations, representative muxes for serial, storage, camera, display, audio, USB, QDSS, and wireless routes, interrupt delivery, PDC wake on mapped GPIOs, and UFS/SDC2 pin configuration. Suspend/resume testing is important because this variant has explicit TLMM wakeup enable metadata.

# Research: sources/linux/drivers/pinctrl/qcom/pinctrl-kaanapali.c

## Purpose

This file describes the Qualcomm Kaanapali TLMM controller for the shared MSM pinctrl driver. It is a large SoC-specific pin database covering GPIO pins 0-216 plus special UFS reset and SDC/QDSD groups, with support for extended GPIO mode and wake IRQ mapping to a PDC-style interrupt controller.

## Important APIs/Data Structures

- `PINGROUP(id, ..., f11)` creates normal GPIO `struct msm_pingroup` entries with 12 function slots: GPIO mode, up to ten alternate mux functions, and an `egpio` function slot. It also sets `egpio_enable = 12`, `egpio_present = 11`, interrupt wakeup bits, interrupt target bit 8, and target value 3.
- `SDC_QDSD_PINGROUP()` describes dedicated SDC/QDSD clock, command, and data groups with mux/IO/IRQ fields disabled and only pull/drive fields populated.
- `UFS_RESET()` describes the dedicated UFS reset group, with output control but no normal mux/IRQ fields.
- `kaanapali_pins[]` declares GPIO descriptors and the special non-GPIO pin descriptors.
- `enum kaanapali_functions`, numerous `*_groups[]` arrays, and `kaanapali_functions[]` expose the mux namespace, including QUP, PCIe, UFS, SDC, QDSS, camera/display/test, audio, WCI/CXC/PTA, phase flags, and `egpio`.
- `kaanapali_groups[]` maps pins to the normal and special group descriptors.
- `kaanapali_pdc_map[]` maps many GPIO numbers to wake IRQ numbers.
- `kaanapali_tlmm` packages SoC data with `.ngpios = 218`, `.wakeirq_map`, `.nwakeirq_map`, and `.egpio_func = 11`.

## Control Flow

The driver registers at `arch_initcall()` time through `kaanapali_tlmm_init()`. OF matching on `qcom,kaanapali-tlmm` invokes `kaanapali_tlmm_probe()`, which passes `kaanapali_tlmm` to `msm_pinctrl_probe()`. Module exit unregisters the platform driver. All pin operations, GPIO handling, interrupt setup, wake IRQ integration, and egpio handling are performed by the common MSM pinctrl code using the encoded SoC data.

## Dependencies

The implementation depends on Linux module, OF, and platform-device infrastructure plus `pinctrl-msm.h`. It relies on the shared Qualcomm driver supporting extended GPIO metadata (`egpio_enable`, `egpio_present`, `.egpio_func`), wakeirq maps, and special groups with disabled mux/IRQ fields. The PDC wake IRQ numbers in `kaanapali_pdc_map[]` must match the interrupt-controller wiring described elsewhere in platform firmware/device tree.

## Integration Points

The binding string is `qcom,kaanapali-tlmm`. Device trees consume the exported group and function names for a broad set of peripherals, including QUP serial engines, storage, PCIe, audio, debug/trace, camera/display/test paths, and WLAN coexistence controls. Wake-capable GPIO consumers integrate through the `wakeirq_map`. Special UFS and SDC/QDSD groups integrate with storage drivers as pinconf targets rather than ordinary GPIOs.

## Risks

This file has a much larger blast radius than the smaller IPQ tables. Risks include incorrect egpio slot numbering, wake IRQ map mistakes, wrong special-group register offsets, and off-by-one errors around the high GPIO numbers and special pins 217-220. The normal `PINGROUP()` macro uses interrupt target bit 8 and wakeup bits that differ from many IPQ drivers; copying assumptions from simpler drivers would be unsafe. The table density also makes DTS string mismatches and function-group omissions likely review targets.

## Test/Build Signals

Build should validate the 12-slot `PINGROUP()` macro, special SDC/UFS macros, function enum coverage, and OF module table. Runtime validation should confirm probe on `qcom,kaanapali-tlmm`, exposure of the expected GPIO range, correct behavior of egpio-capable pads, successful wake IRQ mapping for representative GPIOs, and pinctrl state application for UFS/SDC/QUP/PCIe/audio/QDSS groups. Suspend/resume wake tests are especially relevant because of `kaanapali_pdc_map[]`.

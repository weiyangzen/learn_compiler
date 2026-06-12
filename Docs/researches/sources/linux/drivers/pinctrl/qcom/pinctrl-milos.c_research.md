# Research: sources/linux/drivers/pinctrl/qcom/pinctrl-milos.c

## Purpose
This file is the Milos TLMM pin controller description for the shared Qualcomm MSM pinctrl core. It enumerates Milos GPIOs, UFS reset, SD/QDSD pins, eGPIO-aware mux slots, wake IRQ mappings, and the device-tree binding for the main TLMM controller.

## Important APIs and Data Structures
- `REG_SIZE` and `PINGROUP` define the per-GPIO register stride, bit positions, interrupt fields, wake bits, I2C pull bit, and eGPIO ownership bits for normal GPIO groups.
- `SDC_QDSD_PINGROUP` creates non-GPIO storage-card pin groups, and `UFS_RESET` creates a special reset group with output control but no IRQ/mux function list.
- `milos_pins[]` declares 171 pins: GPIO 0-167 plus UFS reset and SDC/QDSD groups.
- `enum milos_functions` and `milos_functions[]` define 112 mux functions, including serial, camera, QDSS, UFS, PCIe, audio, debug, and `egpio`.
- `milos_groups[]` contains 168 GPIO groups plus special UFS/SD/QDSD entries.
- `milos_pdc_map[]` maps selected GPIOs to PDC wake IRQs.
- `milos_tlmm` sets `.ngpios = 168`, `.wakeirq_map`, `.nwakeirq_map`, and `.egpio_func = 11`.

## Control Flow
The platform driver registers at `arch_initcall`. OF matching uses `qcom,milos-tlmm`; `milos_tlmm_probe()` calls `msm_pinctrl_probe(pdev, &milos_tlmm)`. After that, the common MSM core handles registration, muxing, GPIO operations, IRQ routing, wake IRQ delegation, suspend/resume, and optional PS_HOLD setup.

## Dependencies
The file includes module, OF, platform-device headers and `pinctrl-msm.h`. It depends on the common core's support for eGPIO via `.egpio_func`, wake IRQ maps via `struct msm_gpio_wakeirq_map`, and the extended `struct msm_pingroup` fields for `intr_wakeup_*`, `i2c_pull_bit`, `egpio_enable`, and `egpio_present`.

## Integration Points
The driver name is `milos-tlmm`, and the OF compatible is `qcom,milos-tlmm`. Device-tree pinctrl states consume groups such as `gpio0`-`gpio167`, `ufs_reset`, SDC/QDSD group names, and the function names generated in `milos_functions[]`. Wakeup-capable GPIOs integrate with a `wakeup-parent` domain through `milos_pdc_map`.

## Risks
The `PINGROUP` macro assigns 12 function slots and treats the final slot as eGPIO; `.egpio_func = 11` must match that layout. Any mismatch between `egpio_present`/`egpio_enable` bits and hardware ownership can leave pins routed away from TLMM. Wake IRQ mappings must match PDC hardware or suspend wake can fail. Special non-GPIO groups use disabled mux/IRQ fields and must remain outside `.ngpios`.

## Test and Build Signals
Build signals are successful compilation with the MSM pinctrl core and no unresolved function group arrays. Runtime signals are binding to `qcom,milos-tlmm`, GPIO 0-167 registration, PDC wake-parent wiring when present, correct behavior of eGPIO mux states, and working pinctrl states for UFS, PCIe, BLSP/serial, camera, and storage interfaces.

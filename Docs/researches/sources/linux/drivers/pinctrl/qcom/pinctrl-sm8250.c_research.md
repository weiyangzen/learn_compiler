# Research: sources/linux/drivers/pinctrl/qcom/pinctrl-sm8250.c

## Purpose

This file is the main Qualcomm SM8250 TLMM pin controller description for the shared MSM pinctrl core. It supplies main GPIO pin descriptors, tile metadata, mux functions, group-to-function tables, special SDC/UFS groups, eGPIO-capable groups, wake IRQ mappings, and platform-driver registration.

## Important APIs/data structures

- `sm8250_tiles` defines three TLMM resource tiles: `west`, `south`, and `north`.
- `sm8250_pins` lists 181 normal GPIO pins and special pins for UFS reset and SDC2.
- `enum sm8250_functions` defines mux IDs, including the SM8250-specific `egpio` mux.
- `sm8250_functions` maps each `MSM_PIN_FUNCTION` to its valid groups.
- `sm8250_groups` is the large `struct msm_pingroup` table. GPIO groups are tiled and macro-generated; special `SDC_PINGROUP` and `UFS_RESET` entries encode nonstandard storage pins.
- `egpio_groups` and the high GPIO group entries around GPIO 146-179 provide eGPIO-capable routes.
- `sm8250_pdc_map` maps selected GPIOs to PDC wake interrupts.
- `sm8250_pinctrl` is the `struct msm_pinctrl_soc_data` instance, with `ngpios = 181`, tile data, wake map data, and `egpio_func = 9`.

## Control flow

`arch_initcall(sm8250_pinctrl_init)` registers `sm8250_pinctrl_driver`. Device-tree compatible `qcom,sm8250-pinctrl` invokes `sm8250_pinctrl_probe()`, which calls `msm_pinctrl_probe(pdev, &sm8250_pinctrl)`. The common MSM pinctrl driver then registers pinctrl, pinmux, pinconf, GPIO, and IRQ support using the static variant tables.

For GPIO groups, the `PINGROUP` macro encodes the group name, mux list, register offsets based on `REG_SIZE * id`, tile, standard bit positions, and eGPIO present/enable bit positions. `sm8250_pinctrl.egpio_func = 9` tells the common core which mux slot/function value corresponds to eGPIO where available.

## Dependencies

- Linux module, OF, and platform-device APIs.
- `"pinctrl-msm.h"` for MSM pinctrl data structures, macros, eGPIO support hooks, wake IRQ mapping support, and `msm_pinctrl_probe`.
- Device-tree compatible string `qcom,sm8250-pinctrl`.
- Device-tree resources named according to `sm8250_tiles`.

## Integration points

- SM8250 board DTS pinctrl states consume these group/function names for QUP, QSPI, TSIF, CCI, camera, PCIe, display, LPASS-related main TLMM lines, UIM, USB, QDSS, SDC, UFS reset, and eGPIO.
- Wake-capable GPIOs integrate with the PDC using `sm8250_pdc_map`.
- Special SDC and UFS reset groups support storage-controller pinctrl states without normal GPIO IRQ semantics.
- LPASS LPI audio pins are handled in the separate `pinctrl-sm8250-lpass-lpi.c`; this file covers main TLMM only.

## Risks

- eGPIO support depends on three pieces staying consistent: the `egpio` mux enum/function, eGPIO group membership, and `egpio_func = 9`.
- Tile assignments must match the SoC register resources. A wrong tile can affect only a subset of pins and be missed by simple boot tests.
- The mux tables are positional. A misplaced function in a `PINGROUP` changes the value written to the hardware mux field.
- `ngpios = 181` must remain aligned with the GPIO descriptor range and special pins after it.
- PDC wake mappings need suspend/resume validation, not just compile coverage.

## Test/build signals

- Build tests should catch missing mux constants, malformed array initializers, and module/OF table issues.
- Boot tests should confirm successful binding to `qcom,sm8250-pinctrl` and registration of the GPIO/pinctrl provider.
- Peripheral tests should cover groups from each tile plus eGPIO-capable groups and storage special groups.
- Suspend/resume tests should verify wake GPIOs declared in `sm8250_pdc_map`.

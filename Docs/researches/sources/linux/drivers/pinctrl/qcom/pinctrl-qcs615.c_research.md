# Research: sources/linux/drivers/pinctrl/qcom/pinctrl-qcs615.c

## Purpose

This file is the Qualcomm QCS615 TLMM pinctrl data driver. It describes QCS615 pins, tile layout, mux functions, GPIO group register fields, UFS reset, SD-card pads, PDC wake IRQ mappings, and a dual-edge wake IRQ erratum flag, then registers the data with the common Qualcomm MSM pinctrl core.

## Important APIs/Data Structures

- `qcs615_tiles[]` names the SoC tiles `south`, `east`, and `west`, with enum values embedded in every group.
- `qcs615_pins[]` declares 131 pinctrl-visible pins: GPIO 0 through GPIO 122, UFS_RESET, SDC1_RCLK, SDC1_CLK/CMD/DATA, and SDC2_CLK/CMD/DATA.
- `PINGROUP(id, _tile, ...)` creates regular GPIO groups with 0x1000-byte register spacing inside the selected tile, standard TLMM mux/config/IRQ bits, and interrupt target value 3.
- `SDC_QDSD_PINGROUP(pg_name, _tile, ...)` describes SD-card pads with tile-specific offsets and no GPIO, mux, or IRQ fields.
- `UFS_RESET()` describes the UFS reset pin on the west tile with output control but no mux or interrupt support.
- `enum qcs615_functions`, per-function group arrays, and `qcs615_functions[]` expose functions including QUP0/QUP1, QSPI, RGMII, camera CCI, MI2S, QDSS, DP/eDP, USB, PCIe, UIM, GCC clocks, GPS/navigation, WLAN, WSA, and test/debug functions.
- `qcs615_groups[]` is explicitly indexed and includes dummy groups to preserve alignment between pin descriptors and group IDs.
- `qcs615_pdc_map[]` maps selected GPIOs to PDC wake IRQ IDs.
- `qcs615_tlmm` sets `.ngpios = 124`, tile metadata, the PDC wake map, and `.wakeirq_dual_edge_errata = true`.

## Control Flow

`qcs615_tlmm_init()` registers `qcs615_tlmm_driver` at `arch_initcall()` time. OF matching on `qcom,qcs615-tlmm` calls `qcs615_tlmm_probe()`, which delegates directly to `msm_pinctrl_probe(pdev, &qcs615_tlmm)`. The common MSM pinctrl core then registers the pin controller, GPIO controller, interrupt handling, tile-aware register access, and wake IRQ behavior. The module exit path unregisters the driver.

## Dependencies

The file depends on Linux module, OF, and platform-device APIs plus the local `pinctrl-msm.h` structures and helpers. It depends on the shared Qualcomm MSM pinctrl core for tile-aware register access, mux/config application, GPIO and IRQ registration, PDC wake IRQ mapping, and the dual-edge wake IRQ errata path.

## Integration Points

- Device trees bind with `compatible = "qcom,qcs615-tlmm"`.
- Consumers reference groups such as `gpio0`, `ufs_reset`, `sdc1_clk`, and `sdc2_data`, and functions such as `qup0`, `qspi`, `rgmii`, `mdp_vsync`, `uim1`, `usb0_hs`, or `qdss_gpio`.
- `.ngpios = 124` means GPIO 0 through GPIO 123 are the GPIO-controller range; SDC pads above that are pinctrl-only, while UFS_RESET sits at pin/group index 123.
- Tile data integrates with the common core for south/east/west register mapping.
- Wake integration uses PDC IDs from `qcs615_pdc_map[]`, and `.wakeirq_dual_edge_errata = true` asks the common core to handle the SoC-specific dual-edge wake behavior.

## Risks

- The `UFS_RESET` group is included at index 123 while `.ngpios` is 124; code that assumes all GPIO-counted groups are normal GPIO pads must account for this special reset group.
- Tile placement errors can direct register access to the wrong TLMM block even when the group number and mux function look correct.
- The wake map is dense and PDC-specific. Incorrect IDs can break suspend wake while leaving normal interrupts functional.
- The dual-edge errata flag changes wake IRQ behavior; removing it could regress edge-triggered wake sources.
- Function names are broad aliases, such as `qup0`, `qup1`, `gcc_gp`, and `qdss_gpio`, so board-level correctness depends on the per-group mux slot order being accurate.

## Test/Build Signals

- Kernel build coverage should catch missing function/group symbols, invalid tile initializers, and struct field mismatches.
- Device-tree checks should validate the `qcom,qcs615-tlmm` compatible and ensure requested group/function names exist.
- Runtime probe should register `qcs615-tlmm`, expose the expected GPIO count, advertise three tiles, and register wake mappings.
- Hardware validation should cover QUP, QSPI, RGMII, camera CCI, USB/PCIe, UFS reset output, SDC pad configuration, GPIO IRQs, and suspend wake on mapped PDC lines, including dual-edge cases.

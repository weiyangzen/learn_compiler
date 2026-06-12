# Research: sources/linux/drivers/phy/qualcomm/phy-qcom-qmp-usb.c

## Purpose

This file implements the main Qualcomm QMP USB3/USB3 UniPHY driver. It programs SoC-specific QSERDES, TX, RX, PCS, and PCS_USB register tables, supports both flat and legacy child-node Device Tree layouts, registers a fixed pipe-clock source, exposes a generic PHY, and handles runtime PM autonomous wake mode.

## Important APIs/Data Structures

- Static `struct qmp_phy_init_tbl` arrays provide hardware programming sequences for many platforms and generations, including IPQ, MSM8996, QDU1000, QCS8300, SA8775P, SC8280XP, SDX55/65/75, SM8150/8250/8350, X1E80100, and Glymur.
- `enum qphy_reg_layout` abstracts PCS register roles: software reset, start control, status, autonomous-mode control, LFPS/RXTERM IRQ clear, power-down control, and optional PCS_MISC clamp enable.
- `qmp_v2_usb3phy_regs_layout` through `qmp_v7_usb3phy_regs_layout` map those roles to generation-specific offsets, including cases where autonomous-mode registers live in PCS_USB.
- `struct qmp_usb_offsets` defines flat memory-layout offsets for SERDES, PCS, PCS_MISC, PCS_USB, TX, and RX regions.
- `struct qmp_phy_cfg` is per-compatible data: offsets, SERDES/TX/RX/PCS/PCS_USB tables, regulator bulk descriptors, register layout, optional power-down delay, and optional PCS-to-PCS_USB offset for legacy bindings.
- `struct qmp_usb` is runtime state: mapped register bases, pipe clock, bulk clocks and resets, regulators, current mode, registered PHY, and fixed-rate pipe-clock hardware.
- `qmp_usb_phy_ops` exposes enable/disable through `.init` and `.exit`, and records the selected mode through `.set_mode`.

## Control Flow

- `qmp_usb_probe()` allocates state, stores driver data for PM callbacks, selects `struct qmp_phy_cfg` from the OF match, gets regulators, parses legacy or flat resources, enables runtime PM but forbids it by default, registers the pipe clock source, creates the PHY, and registers the OF PHY provider.
- `qmp_usb_parse_dt()` maps one platform resource, derives register bases from `cfg->offsets`, initializes optional bulk clocks, gets the `"pipe"` clock, and acquires modern resets named `"phy_phy"` and `"phy"`.
- `qmp_usb_parse_dt_legacy()` maps parent SERDES plus child TX/RX/PCS/optional PCS_MISC resources, handles known overlapping PCS mappings for selected compatibles, derives PCS_USB from `pcs_usb_offset`, gets the child pipe clock, discovers all bulk clocks, and acquires legacy resets named `"phy"` and `"common"`.
- `qmp_usb_init()` enables regulators, asserts/deasserts resets, enables bulk clocks, and sets PCS `SW_PWRDN`.
- `qmp_usb_power_on()` programs SERDES, TX, RX, PCS, and optional PCS_USB tables, applies an optional short power-down delay, clears PCS reset, starts SERDES and PCS, and polls until `PHYSTATUS` clears.
- `qmp_usb_power_off()` disables the pipe clock, asserts PCS software reset, stops SERDES/PCS, and clears `SW_PWRDN`; `qmp_usb_exit()` then asserts resets and disables bulk clocks and regulators.
- Runtime suspend checks whether the PHY is initialized, enables autonomous wake interrupts and optional clamp handling, then disables clocks. Runtime resume enables clocks and disables autonomous mode.

## Dependencies

- Linux kernel subsystems: platform driver, Device Tree, generic PHY, runtime PM, clock provider/consumer APIs, reset controller API, regulator consumer API, MMIO mapping, and `readl_poll_timeout()`.
- Shared QMP helpers and register definitions are included from `phy-qcom-qmp-common.h`, `phy-qcom-qmp.h`, PCS misc headers, and PCS USB v4 through v8 headers.
- The driver depends on Device Tree resources, clocks, resets, supplies, and `clock-output-names` matching either the flat binding or legacy child-node binding.
- The fixed pipe clock is registered with `of_clk_add_hw_provider()` and is expected to become the parent source for the controller-side gated pipe clock.

## Integration Points

- USB host/device controllers consume the PHY through the Linux generic PHY framework and may set mode to host/device SS for runtime PM wake behavior.
- GCC or an equivalent clock controller consumes the registered 125 MHz `pipe_clksrc`, while this PHY driver consumes the gated `"pipe"` clock.
- Runtime PM integrates with USB low-power states by enabling LFPS/RXTERM autonomous wake detection and optional PCS_MISC clamp behavior.
- OF compatibles select configs for devices including `qcom,glymur-qmp-usb3-uni-phy`, IPQ5424/IPQ6018/IPQ8074/IPQ9574, MSM8996, QCS8300, QDU1000, SA8775P, SC8180X, SC8280XP, SDM845, SDX55/65/75, SM8150/8250/8350, and X1E80100.

## Risks

- Register programming is entirely table-driven; a wrong table, table count, or register-layout mapping can fail link training without compile-time detection.
- The legacy parser deliberately permits nonexclusive overlapping PCS mappings for selected compatibles. Removing that workaround can break existing bindings.
- Runtime PM uses `qmp->phy->init_count` to skip uninitialized hardware; incorrect init/exit pairing by consumers can make suspend/resume touch powered-down registers.
- `pcs_usb` may be absent, derived from an offset, or mapped directly. Autonomous-mode and PCS_USB table writes must use the right base for each generation.
- `has_pwrdn_delay` is platform-specific. Omitting the delay on affected platforms can race hardware exit from power-down.

## Test/Build Signals

- Build signal: this file registers the `qcom-qmp-usb-phy` platform driver and requires the referenced PCS/PCS_USB/QSERDES macros and QMP helper APIs.
- Probe signal: useful failures include regulator acquisition, resource mapping, pipe-clock lookup, reset lookup, pipe-clock provider registration, and PHY creation.
- Runtime signal: `qmp_usb_power_on()` succeeds only when PCS `PHYSTATUS` clears before `PHY_INIT_COMPLETE_TIMEOUT`.
- PM signal: runtime suspend/resume should show clocks disabled/re-enabled while autonomous wake control and interrupt-clear bits are toggled correctly.

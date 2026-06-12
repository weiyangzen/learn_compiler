# Research: sources/linux/drivers/phy/qualcomm/phy-qcom-qmp-usb-legacy.c

## Purpose

This file implements the legacy Qualcomm QMP USB3 PHY driver for older USB+DP shared PHY designs. It programs USB3 QMP SERDES/TX/RX/PCS blocks, coordinates a DP common block reset/mode sequence, registers a fixed 125 MHz pipe clock source, and exposes the hardware through the generic PHY framework with runtime PM autonomous-mode support.

## Important APIs/Data Structures

- `struct qmp_phy_init_tbl` is defined locally with `offset`, `val`, and `lane_mask`; `QMP_PHY_INIT_CFG()` and `QMP_PHY_INIT_CFG_LANE()` create full-lane or lane-specific table entries.
- `enum qphy_reg_layout` names PCS register roles used across hardware generations: software reset, start control, PCS status, autonomous-mode control, LFPS/RXTERM IRQ clear, and power-down control.
- `qmp_v3_usb3phy_regs_layout`, `qmp_v4_usb3phy_regs_layout`, and `qmp_v5_usb3phy_regs_layout` map those roles to generation-specific PCS or PCS_USB offsets.
- `struct qmp_usb_legacy_offsets` describes flat resource offsets for SERDES, PCS, PCS_USB, TX, and RX on non-child-node bindings.
- `struct qmp_phy_cfg` ties a compatible to init tables, clock names, reset names, regulator names, register layout, and optional `pcs_usb_offset`.
- `struct qmp_usb` holds runtime mappings for SERDES, PCS, PCS_USB, TX/RX, optional TX2/RX2, optional `pcs_misc`, the DP common block, pipe clock, bulk resources, current PHY mode, and the registered PHY.
- The PHY operation table `qmp_usb_legacy_phy_ops` exposes enable/disable through `.init` and `.exit`, plus `.set_mode`.

## Control Flow

- `qmp_usb_legacy_probe()` allocates runtime state, selects match data, initializes clock/reset/regulator bulk resources, parses legacy child-node or flat mappings, enables runtime PM in a forbidden-by-default state, registers the pipe clock provider, creates the PHY, and registers an OF PHY provider.
- `qmp_usb_legacy_parse_dt_legacy()` maps the parent SERDES and DP common resources plus child-node TX/RX/PCS/TX2/RX2/optional PCS_MISC regions, obtains the child pipe clock, and derives PCS_USB from `pcs_usb_offset` when needed.
- `qmp_usb_legacy_parse_dt()` maps one flat resource, derives offsets from `struct qmp_usb_legacy_offsets`, and gets the `"pipe"` clock.
- `qmp_usb_legacy_init()` enables regulators, asserts/deasserts resets, enables bulk clocks, initializes the DP common block with USB3+DP mode and reset overrides, then sets PCS `SW_PWRDN`.
- `qmp_usb_legacy_power_on()` programs SERDES, TX/RX lane 1, TX/RX lane 2, and PCS tables, waits briefly, clears PCS software reset, starts SERDES and PCS, then polls PCS status until `PHYSTATUS` clears.
- `qmp_usb_legacy_power_off()` disables the pipe clock, asserts PCS software reset, clears SERDES/PCS start bits, and clears `SW_PWRDN`.
- Runtime suspend enables autonomous wake detection, clears pending LFPS/RXTERM interrupts, disables the pipe and bulk clocks, and runtime resume reverses that sequence.

## Dependencies

- Linux kernel subsystems: platform driver, generic PHY, Device Tree, clock provider/consumer APIs, reset controller API, regulator consumer API, runtime PM, MMIO, and polling helpers.
- Qualcomm register headers provide PCS USB v4/v5, PCS misc v3, and DP common v3 offsets.
- The DP common block is a required part of the legacy shared USB+DP sequence through registers such as `QPHY_V3_DP_COM_RESET_OVRD_CTRL`, `QPHY_V3_DP_COM_PHY_MODE_CTRL`, and `QPHY_V3_DP_COM_TYPEC_CTRL`.
- Device Tree must provide correct parent and child resources for legacy bindings, or a compatible flat mapping plus clocks, resets, regulators, and `clock-output-names`.

## Integration Points

- Generic PHY consumers interact through the PHY created in `qmp_usb_legacy_probe()` and translated with `of_phy_simple_xlate`.
- GCC or another clock controller consumes the registered fixed-rate pipe clock source; the driver itself consumes the gated pipe clock.
- Runtime PM integrates with USB host/device low-power flows by programming autonomous wake interrupts based on `PHY_MODE_USB_HOST_SS`, `PHY_MODE_USB_DEVICE_SS`, or other modes.
- The OF match table covers legacy compatibles such as `qcom,sc7180-qmp-usb3-phy`, `qcom,sdm845-qmp-usb3-phy`, `qcom,sm8150-qmp-usb3-phy`, `qcom,sm8250-qmp-usb3-phy`, `qcom,sm8350-qmp-usb3-phy`, and `qcom,sm8450-qmp-usb3-phy`.

## Risks

- The file always programs lane 2 in `qmp_usb_legacy_power_on()`, so bindings and mappings must match the legacy two-lane USB+DP hardware assumptions.
- DP common initialization is tightly ordered; incorrect reset override, Type-C orientation, or mode bits can affect both USB3 and DP paths.
- Runtime PM autonomous-mode logic depends on interrupt clear writes toggling one then zero; simplifying that sequence can leave stale wake state.
- Legacy child bindings use fixed resource indexes. Any Device Tree mismatch can map TX/RX/PCS blocks incorrectly.
- The file duplicates concepts that also exist in the newer USB QMP driver, but the local table type, DP common setup, and two-lane handling make direct refactors risky.

## Test/Build Signals

- Build signal: successful compilation requires all referenced QSERDES, PCS, and DP common register macros and the generic PHY/PM APIs.
- Probe signal: failures are expected for missing clocks, resets, regulators, pipe clock, `clock-output-names`, child resources, or PHY creation.
- Runtime signal: `qmp_usb_legacy_power_on()` succeeds only when PCS `PHYSTATUS` clears before `PHY_INIT_COMPLETE_TIMEOUT`.
- Low-power signal: runtime suspend/resume should disable and restore clocks while preserving autonomous wake detection for USB host/device modes.

# Research: sources/linux/drivers/phy/qualcomm/phy-qcom-qmp-combo.c

## Purpose

This is the Qualcomm QMP USB3/USB4 plus DisplayPort combo PHY driver. It supports many SoC compatibles by combining large per-SoC USB and DP initialization tables with shared control logic for common-block power, Type-C orientation/mux mode, USB SuperSpeed bring-up, DP link-rate configuration, DP clock providers, runtime PM, and legacy/new device-tree layouts.

## Important APIs/Data Structures

- `enum qmpphy_mode` tracks USB3+DP, DP-only, or USB3-only operation.
- `enum qphy_reg_layout` indexes version-specific register offsets supplied by layout arrays such as `qmp_v3_usb3phy_regs_layout`, `qmp_v6_usb3phy_regs_layout`, and `qmp_v8_n3_usb43dpphy_regs_layout`.
- `struct qmp_combo_offsets` describes a flat MMIO map for COM, USB lanes/PCS, and DP SERDES/TX/PHY regions.
- `struct qmp_phy_cfg` is the per-compatible contract: USB init tables, DP init tables, DP link-rate tables, swing/pre-emphasis tables, callbacks, reset/regulator lists, register layout, and quirks.
- `struct qmp_combo` stores all mapped regions, clocks, resets, regulators, mutex/refcounts, USB and DP PHYs, DP options, clock hardware, Type-C switch/mux state, and current orientation.
- `qmp_combo_usb_phy_ops` and `qmp_combo_dp_phy_ops` expose separate USB and DP PHY behavior from one hardware block.

## Control Flow

- Probe allocates `struct qmp_combo`, selects match data, initializes resets and regulators, parses either legacy child-node resources or a modern flat resource, derives initial Type-C mode/orientation from switches or `data-lanes`, registers a DRM AUX bridge, enables runtime PM in forbidden state, registers PIPE/DP clocks, creates USB and DP PHYs, and registers the PHY provider.
- `qmp_combo_com_init()` reference-counts common-block power. On first init it enables regulators, asserts/deasserts resets, enables bulk clocks, powers the COM block, overrides reset control, applies orientation and optional CC polarity inversion, selects USB/DP mode, releases the selected resets, and powers PCS.
- USB init calls common init, runs `qmp_combo_usb_power_on()`, writes SERDES/TX/RX/PCS/PCS_USB tables, enables the PIPE clock, releases PHY reset, starts SERDES/PCS, and polls for `PHYSTATUS` clear.
- DP init calls common init and the configured AUX init callback. DP power-on programs base and link-rate SERDES tables, lane TX tables, swing/pre-emphasis, link clocks, DP PHY mode, and polls readiness/status bits.
- Type-C switch and mux callbacks reconfigure orientation or mode by powering down active pieces, forcing common exit/init, and restarting USB or DP AUX state when needed.
- Runtime suspend enables autonomous USB wake detection, disables PIPE and bulk clocks, and runtime resume reenables clocks and disables autonomous mode.

## Dependencies

- Generic PHY framework, Type-C switch/mux framework, DRM AUX bridge helper, runtime PM, common clock provider APIs, regulator and reset bulk APIs, OF graph helpers, MMIO accessors, and polling helpers.
- The helper definitions in `phy-qcom-qmp-common.h` are used to apply register tables.
- Numerous listed DP register headers define the register constants used by callback implementations and tables.

## Integration Points

- Compatible strings include `qcom,glymur-qmp-usb3-dp-phy`, `qcom,sar2130p-qmp-usb3-dp-phy`, `qcom,sc7180-qmp-usb3-dp-phy`, `qcom,sc8280xp-qmp-usb43dp-phy`, `qcom,sm8750-qmp-usb3-dp-phy`, and others.
- Consumers can request either USB3 or DP PHYs through `qmp_combo_phy_xlate()` in the modern binding or simple child-node translation in legacy bindings.
- Clock consumers receive a USB PIPE clock plus DP link and VCO-div/pixel clocks.
- Type-C policy managers integrate through `mode-switch` and `orientation-switch`; static board wiring can instead be inferred from OF graph `data-lanes`.

## Risks

- The driver coordinates shared hardware between two PHY consumers; mistakes in `init_count`, `usb_init_count`, or `dp_init_count` can power off shared resources prematurely or leave them enabled.
- `qmp_combo_dp_power_on()` does not propagate return values from DP SERDES/PHY configuration callbacks, so unsupported link rates or timeout failures can be masked.
- Type-C mux switching intentionally defers mode changes while DP is powered; consumers need correct power-off ordering to allow mode transitions.
- Register tables and layout arrays must stay aligned with `enum qphy_reg_layout`; a wrong index silently writes the wrong offset.
- Runtime PM autonomous mode assumes PCS/PCS_USB/PCS_MISC/PCS_AON availability matches the selected layout.

## Test/Build Signals

- Build signal is successful compilation of the large compatible table and registration of `qcom-qmp-combo-phy`.
- Probe testing should cover both modern flat bindings and legacy `usb3-phy`/`dp-phy` child-node bindings.
- USB runtime signal is successful PIPE clock use, SuperSpeed link training, and no `phy initialization timed-out` poll failure.
- DP runtime signal is successful AUX setup, link rates 1.62/2.7/5.4/8.1 Gbps, voltage/pre-emphasis updates, and valid DP link/pixel clock rates.
- Type-C validation should exercise normal/reverse orientation and USB-only, DP-only, and USB+DP mux states.

# Research: sources/linux/drivers/phy/qualcomm/phy-qcom-pcie2.c

## Purpose

This driver controls an older Qualcomm PCIe Gen2 PHY block exposed by the `qcom,pcie2-phy` compatible. It programs PARF/PCS tuning registers, handles PHY and PIPE resets, registers the PHY-provided fixed-rate PIPE clock source, and exposes a single generic PHY to PCIe host/controller code.

## Important APIs/Data Structures

- `struct qcom_phy` stores the device, MMIO base, two regulators, PHY and PIPE resets, and the PIPE clock.
- `qcom_pcie2_ops` provides `.init`, `.power_on`, `.power_off`, and `.exit`.
- `phy_pipe_clksrc_register()` creates a 250 MHz fixed-rate `pipe_clksrc` provider using the `clock-output-names` property.
- Register constants cover PARF status, reset, refclk control, swing, de-emphasis, equalization, and PCS control fields.

## Control Flow

- Probe maps resource 0, registers the fixed-rate pipe clock source, obtains `vdda-vp` and `vdda-vph`, gets the PIPE clock, gets `phy` and `pipe` resets, creates the PHY, stores driver data, and registers an OF PHY provider.
- `.init` deasserts the PHY reset and enables both regulators, reasserting the PHY reset if regulator enable fails.
- `.power_on` selects/programs the reference clock source, asserts PHY software reset, writes swing/de-emphasis/RX EQ/TX termination/loopback values, deasserts software reset, deasserts PIPE reset, sets and enables a 250 MHz PIPE clock, then polls `PCIE20_PARF_PHY_STTS` for initialization complete.
- `.power_off` asserts PHY software reset, disables the PIPE clock, and asserts PIPE reset.
- `.exit` disables regulators and asserts PHY reset.

## Dependencies

- Generic PHY framework, clock provider framework, reset framework, regulator bulk APIs, platform MMIO resources, and `readl_poll_timeout()`.
- Device tree must provide `clock-output-names`, regulator supplies, reset names, and the PIPE clock expected by the driver.

## Integration Points

- PCIe controller drivers consume the PHY through OF PHY lookup.
- GCC consumes the fixed-rate `pipe_clksrc` provider and supplies the gated `pipe_clk` back to this driver.
- The driver’s register programming is tightly tied to Gen2 PCIe analog values such as TX amplitude, de-emphasis, RX equalization, and loopback disable.

## Risks

- If polling `PCIE20_PARF_PHY_STTS` fails, the error path returns without disabling the PIPE clock or reasserting PIPE reset.
- `clk_set_rate()` is not checked; an unsupported rate would only be noticed later through clock enable or link failures.
- Timing and magic register constants are hardware-specific and have no validation in the driver.
- The `.init` error message says “pipe reset” while deasserting `phy_reset`, which can mislead debugging.

## Test/Build Signals

- Build signal is successful module registration as `phy-qcom-pcie2`.
- Probe validation should confirm fixed-clock provider registration from `clock-output-names` and acquisition of both resets and regulators.
- Runtime signal is PCIe link training after `.init` and `.power_on`, plus clean link shutdown after `.power_off` and `.exit`.
- Failure signals include PIPE clock enable errors, reset acquisition/deassertion failures, and `phy initialization failed` from the PARF status poll.

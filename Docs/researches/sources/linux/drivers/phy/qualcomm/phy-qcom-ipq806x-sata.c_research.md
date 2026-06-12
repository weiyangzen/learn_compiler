# Research: sources/linux/drivers/phy/qualcomm/phy-qcom-ipq806x-sata.c

## Purpose
This file implements the Qualcomm IPQ806x SATA PHY driver. It programs TX pre-emphasis, TX amplitude, RX equalization, spread-spectrum clocking, reference enable, and reset bits through MMIO, exposing init/exit via generic PHY.

## Important APIs/Data Structures
- `struct qcom_ipq806x_sata_phy` stores MMIO base, `cfg` clock, and device pointer.
- Bitfield helper macros define parameter fields in `SATA_PHY_P0_PARAM0` through `SATA_PHY_P0_PARAM4`.
- `qcom_ipq806x_sata_phy_ops` implements `.init` and `.exit`.

## Control Flow
Probe maps registers, creates the PHY, gets and enables the `cfg` clock, and registers a simple provider. Init sets SSC, updates Gen1/2/3 pre-emphasis and amplitude fields, programs RX EQ, asserts PHY reset, enables reference SSP while reset is asserted, waits briefly after a memory barrier, then clears reset. Exit asserts PHY reset.

## Dependencies
The driver depends on generic PHY, clk APIs, MMIO accessors, platform devices, OF matching, and delay/barrier helpers.

## Integration Points
The IPQ806x SATA controller consumes this PHY through a simple phandle. The configuration clock is held enabled for the driver lifetime and released on remove.

## Risks
The source writes `0x55` into fields whose masks are narrower than the literal, relying on the helper macro and masks to truncate correctly. There is no lock/status polling after reset release, so link failures must be diagnosed at the SATA controller level.

## Test/Build Signals
Signals include successful `cfg` clock enable, provider registration for `qcom,ipq806x-sata-phy`, expected register writes during init, and SATA link establishment after reset release.

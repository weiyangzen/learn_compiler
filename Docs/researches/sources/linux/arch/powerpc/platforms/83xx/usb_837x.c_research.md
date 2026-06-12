# Research: sources/linux/arch/powerpc/platforms/83xx/usb_837x.c

## Purpose
This helper configures USB clocks and ULPI/serial pinmux for MPC837x systems.

## Important APIs/Data Structures
The exported API is `mpc837x_usb_cfg()`. It relies on DT `phy_type` and IMMR register constants from `mpc83xx.h`.

## Control Flow
The function finds the `fsl-usb2-dr` node and rejects absent or disabled nodes. It validates that `phy_type` is `ulpi` or `serial`, maps the IMMR region, forces the USB clock ratio in SCCR, sets the SICRL USB mux field to the ULPI/serial setting, and unmaps everything.

## Dependencies
Depends on OF node availability checks, IMMR mapping, and 83xx clock/pinmux register definitions.

## Integration Points
Called by `mpc837x_rdb.c` during architecture setup.

## Risks
The helper only supports ULPI/serial and will fail fast on other PHY types. It assumes the same mux programming is valid for both accepted PHY types.

## Test/Build Signals
Build signals are linkage into 837x board files. Runtime signals are warnings for unsupported PHY types and successful USB bring-up when DT data matches expectations.

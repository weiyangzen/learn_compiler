# Research: sources/linux/drivers/phy/sophgo/Kconfig

## Purpose
This Kconfig file exposes the Sophgo CV18XX/SG200X USB2 PHY driver option.

## Important APIs/Data Structures
The only symbol is `PHY_SOPHGO_CV1800_USB2`, a tristate option under `ARCH_SOPHGO || COMPILE_TEST`. It depends on `MFD_SYSCON` and `USB_SUPPORT`, and selects `GENERIC_PHY`.

## Control Flow
There is no runtime flow. At configuration time, enabling the symbol causes the adjacent Makefile to build `phy-cv1800-usb2.o`.

## Dependencies
The option encodes the driver's dependency on syscon-backed control registers, USB subsystem presence, and generic PHY support.

## Integration Points
The selected driver is intended for the DWC2 USB controller on Sophgo CV18XX/SG200X-family SoCs.

## Risks
Because the block is wrapped in `if ARCH_SOPHGO || COMPILE_TEST`, ordinary non-Sophgo builds cannot select it unless compile-test mode is enabled. Missing `MFD_SYSCON` prevents the symbol even though the driver itself is otherwise small.

## Test/Build Signals
Expected build signal is `CONFIG_PHY_SOPHGO_CV1800_USB2=y/m` producing `phy-cv1800-usb2.o`. Compile-test coverage should include syscon and USB support.

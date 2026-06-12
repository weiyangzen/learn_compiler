# Research: sources/linux/drivers/phy/broadcom/phy-brcm-usb-init-synopsys.c

## Purpose
This helper file supplies Broadcom STB Synopsys-based USB initialization operations for newer families such as BCM7216, BCM7211 B0, and BCM74110. It is not a standalone driver; it fills `brcm_usb_init_params` with family-specific operation tables used by the composite Broadcom USB PHY driver.

## Important APIs/Data Structures
The central interface is `struct brcm_usb_init_ops`, populated by `bcm74110_ops`, `bcm7216_ops`, and `bcm7211b0_ops`. Exported initializer functions `brcm_usb_dvr_init_74110()`, `brcm_usb_dvr_init_7216()`, and `brcm_usb_dvr_init_7211b0()` set `family_name` and `ops` in `struct brcm_usb_init_params`. Helpers manipulate controller, USB PHY, XHCI global, BDC EC, MDIO, and optional PIARBCTL syscon registers through `params->regs[]`.

## Control Flow
Common setup starts with `usb_init_ipp()` to program over-current and power polarity, then family `init_common` powers or unpowers USB, selects port mode, configures wake support, and applies PHY-specific setup. BCM7216 toggles power and optionally sets COMMONONN; BCM74110 extends that with S2 clock and USB2 PHY tuning values; BCM7211 B0 initializes PIARBCTL, USB PHY PLL/LDO, waits up to 200 ms for PLL lock, selects PHY mode, adjusts BDC read transaction size, disables the power-up FSM, and applies an MDIO eye fix. `init_xhci` deasserts XHCI reset. Uninit paths either enable wake-related clocks/PME or power down PHY/XHCI, depending on `wake_enabled`. Dual-role helpers read and write `USB_DEVICE_CTL1` port mode.

## Dependencies
This file depends on `phy-brcm-usb-init.h` for `brcm_usb_init_params`, register indices, and access macros, plus Broadcom STB SoC definitions, regmap, MMIO accessors, and delay helpers. It is linked via the Broadcom PHY Makefile into the `phy-brcm-usb-dvr` composite object.

## Integration Points
The exported `brcm_usb_dvr_init_*` functions are called by the broader Broadcom STB USB PHY driver to select family behavior. The operation table hooks integrate with controller init/uninit, XHCI reset, wake handling, and dual-role mode switching.

## Risks
The MDIO helper uses busy waits on the DWC2 MDIO status bit without a timeout. Several initialization constants are hardware-specific magic values. The BCM7211 B0 PLL lock loop times out silently in the shown code path because it breaks or exhausts the counter without returning an explicit error. Wake-enabled and non-wake uninit paths program very different power states and can affect suspend/resume reliability.

## Test/Build Signals
Build signal is successful linking of `phy-brcm-usb-dvr` with this object. Runtime signals include family name selection, correct port-mode programming, XHCI reset deassertion, USB2/USB3 enumeration, suspend/resume wake behavior, and BCM7211 B0 PLL lock/eye-fix success.

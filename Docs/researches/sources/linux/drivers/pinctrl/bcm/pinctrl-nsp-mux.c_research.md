# Research: sources/linux/drivers/pinctrl/bcm/pinctrl-nsp-mux.c

## Purpose
This file implements the Broadcom Northstar Plus IOMUX pinctrl driver. It exposes group-based muxing for SPI, I2C, MDIO, PWM/GPIO-B, UART, SyncE, SATA LEDs, SDIO, switch LEDs, NAND, and eMMC, while also supporting per-pin GPIO request/free transitions for pins that can be individually muxed to GPIO.

## Important APIs/Data Structures
`struct nsp_mux` describes a mux register base, bit shift, mask, and alternate value. `struct nsp_mux_log` tracks already-programmed mux fields to prevent conflicting double configuration. `struct nsp_pin` stores pin number, name, and GPIO-select bit value used by the GPIO request path. `struct nsp_pinctrl` owns three MMIO bases, static group/function tables, mux log, and spinlock. The driver registers `nsp_pinctrl_ops`, `nsp_pinmux_ops`, and `nsp_pinctrl_desc`.

## Control Flow
Probe allocates state, maps three resources, initializes mux-log entries from `nsp_pin_groups`, builds pin descriptors with GPIO-select `drv_data`, and registers pinctrl with devm helpers. Function and group callbacks expose static arrays. `nsp_pinmux_enable()` validates selectors and calls `nsp_pinmux_set()`, which checks the mux log, selects the correct base, and updates one register under lock. `gpio_request_enable` and `gpio_disable_free` toggle the per-pin GPIO selection bit in `base0`.

## Dependencies
The file depends on Linux pinctrl core, platform MMIO mapping, OF matching, and direct `readl()`/`writel()` access. It includes internal pinctrl headers and assumes three hardware register resources in the device-tree node matching `brcm,nsp-pinmux`.

## Integration Points
The compatible string is `brcm,nsp-pinmux`. Other devices consume this through device-tree pinctrl states, and the NSP GPIO driver in the listed set depends on these mux selections for ChipCommonA GPIO behavior. GPIO request callbacks integrate with pinctrl-gpio paths so gpiolib requests can force pins into GPIO mode.

## Risks
The mux-log is indexed over group definitions, so table order and duplicate mux fields must stay coherent. PWM selection has special dependency on corresponding GPIO-B selection, which can be missed by simple pinctrl states. GPIO request/free manipulates `base0` by pin number, so pin-number/register-bit assumptions are critical. The driver has no pinconf operations; electrical settings live in the companion GPIO driver.

## Test/Build Signals
Build should cover the Broadcom NSP pinctrl option. Runtime signals include successful probe of `brcm,nsp-pinmux`, correct debugfs function/group exposure, successful mux changes for representative fixed groups and GPIO-capable pins, and rejection of conflicting mux state attempts with the expected double-configuration error.

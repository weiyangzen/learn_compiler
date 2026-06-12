# Research: sources/linux/drivers/phy/rockchip/phy-rockchip-inno-usb2.c

## Purpose

This driver supports Rockchip USB2 PHYs based on the Innosilicon IP block. It exposes host and OTG PHY ports, manages suspend/resume and 480 MHz PHY clock output, handles OTG ID/VBUS extcon state, performs charger detection, processes host disconnect/linestate interrupts, and applies SoC-specific register tuning.

## Important APIs/Data Structures

`struct rockchip_usb2phy` stores device state, GRF and optional USBGRF regmaps, input clocks, exported 480 MHz clock, reset control, charger state/type, extcon device, optional combined IRQ, selected SoC config, and per-port state. `struct rockchip_usb2phy_port` stores the generic PHY, port type, suspend/VBUS/host-disconnect state, IRQs, mutex, delayed work items, register config pointer, extcon notifier, OTG state, and `dr_mode`.

Register data is table-driven through `struct usb2phy_reg`, `struct rockchip_usb2phy_port_cfg`, `struct rockchip_chg_det_reg`, and `struct rockchip_usb2phy_cfg`. `rockchip_usb2phy_ops` implements `.init`, `.exit`, `.power_on`, and `.power_off`. The file also registers a `clk_usbphy_480m` clock using `rockchip_usb2phy_clkout_ops`.

## Control Flow

Probe resolves the GRF regmap from either parent syscon or `rockchip,usbgrf`, handles RV1108's separate USBGRF, reads `reg`, selects a matching config table entry, registers or obtains extcon, gets optional PHY reset and optional input clocks, registers the 480 MHz output clock provider, enables input clocks, runs optional SoC tuning, creates PHYs for `host-port` and `otg-port` children, initializes each port's work/IRQs/mode, registers a PHY provider, and requests an optional combined interrupt.

`init()` enables relevant detection interrupts and schedules OTG or host state work. OTG init enables BVALID and ID detection for dual-role/device-capable modes, then schedules `otg_sm_work`. Host init enables disconnect and linestate detection and schedules `sm_work`.

`power_on()` enables the exported 480 MHz clock, clears PHY suspend, optionally resets the PHY after leaving low-power mode, waits for UTMI clock stability, and marks the port active. `power_off()` sets PHY suspend, marks the port suspended, and disables the 480 MHz clock. `exit()` cancels delayed work for the relevant port.

The OTG work state machine reacts to VBUS and `EXTCON_USB_HOST`, performs charger detection before declaring SDP/CDP/DCP, powers the PHY according to cable type, and publishes extcon states. The charger work implements DCD, primary detection, and secondary detection stages. The host work monitors UTMI linestate and optional host-disconnect state to suspend disconnected host ports and resume on reconnect. IRQ handlers clear per-event status bits and trigger the appropriate state work.

## Dependencies

The driver depends on generic PHY, USB common helpers, extcon, power supply charger type enums, platform device, OF and OF IRQ helpers, syscon/regmap, clocks and clock provider APIs, reset control, GPIO header availability, mutexes, delayed work, jiffies, and USB OTG state definitions. Kconfig requires OF, common clock, extcon, and USB support.

## Integration Points

USB controllers consume child PHYs from `host-port` and `otg-port` nodes. Device tree provides compatible strings for PX30, RK3036, RK3128, RK3228, RK3308, RK3328, RK3366, RK3399, RK3562, RK3568, RK3576, RK3588, and RV1108, plus `reg`, optional `rockchip,usbgrf`, child IRQ names, optional external `extcon`, optional reset `phy`, and optional clock-output naming. Extcon publishes USB, host, SDP, CDP, DCP, and slow charger cables. Other clock consumers can use the PHY's 480 MHz clock output.

## Risks

The driver is highly table-driven; a wrong `reg` or compatible selects no config or the wrong register layout. Some SoCs use combined interrupts while others use per-port IRQs, making device-tree IRQ naming critical. Charger detection and OTG role work are asynchronous and share state with IRQ handlers; mutex coverage is per port, while charger state is shared per PHY. `rockchip_usb2phy_reset()` is called during power-on for all variants even though comments specifically mention RK3588 behavior, so reset availability and side effects must be checked per SoC. Host suspend decisions rely on UTMI linestate and optional host-disconnect bits, which can misclassify FS/LS states if register tables are wrong.

## Test/Build Signals

Build requires generic PHY, common clock, extcon, USB common, regmap/syscon, reset, power-supply types, workqueue, OF IRQ, and platform APIs. Runtime validation should cover probe for each compatible table, clock provider registration and prepare/unprepare, host-port suspend/resume on disconnect/connect, OTG ID and BVALID interrupts, external and internally allocated extcon paths, charger detection for SDP/CDP/DCP, combined IRQ and per-child IRQ modes, and SoC tuning callbacks for RK3128, RK3576, and RK3588.

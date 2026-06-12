# Research: sources/linux/drivers/usb/phy/phy-am335x-control.h

## Purpose
This header defines the private control contract between the AM335x USB control-module driver and AM335x USB PHY driver.

## Important APIs/Data Structures
`struct phy_control` contains two callbacks: `phy_power()` for role-aware power state and `phy_wkup()` for wakeup enable state. Inline wrappers `phy_ctrl_power()` and `phy_ctrl_wkup()` call those callbacks. `am335x_get_phy_control()` is declared for consumers.

## Control Flow
The header contains only inline dispatch. Runtime control flow depends on the callback implementation installed by `phy-am335x-control.c`; callers do not know register layout directly.

## Dependencies
It assumes `u32`, `bool`, `struct device`, and `enum usb_dr_mode` definitions are already available through including source headers. It is included by the AM335x control and PHY source files.

## Integration Points
The header is the narrow integration point that lets `phy-am335x.c` power USB0/USB1 PHYs without mapping the shared control module itself.

## Risks
The inline wrappers do not validate a null `phy_ctrl` or callback pointers, so callers must defer or fail before invoking them. The interface is private and tightly coupled to the AM335x driver pair.

## Test/Build Signals
Build validation is direct compilation of both AM335x source files. Runtime validation is successful PHY init/shutdown and suspend/resume wake calls through this callback table.

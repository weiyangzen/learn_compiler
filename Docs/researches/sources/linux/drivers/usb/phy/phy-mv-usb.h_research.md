# Research: sources/linux/drivers/usb/phy/phy-mv-usb.h

## Purpose
This header defines Marvell USB OTG controller register bits, timer constants, and state structures for Marvell OTG PHY/controller code.

## Important APIs/Data Structures
Important definitions include `USBCMD_*`, `OTGSC_*`, timer constants such as `T_A_WAIT_BCON`, enums `otg_function` and `mv_otg_timer`, `struct mv_otg_ctrl` for OTG FSM inputs/timeouts, `struct mv_otg_regs` for operational registers, and `struct mv_otg` for PHY/controller runtime state.

## Control Flow
There is no executable control flow. The header provides constants and structures that consuming Marvell OTG code would use to drive timers, workqueues, role state, IRQ status, clocks, and mapped register access.

## Dependencies
It depends only on basic Linux types in this file, though the declared structs reference `struct usb_phy`, `struct platform_device`, `struct delayed_work`, `struct workqueue_struct`, `spinlock_t`, `struct clk`, and `struct mv_usb_platform_data` from including contexts.

## Integration Points
The structure layout suggests integration with a platform device, a legacy USB PHY, workqueue-driven OTG processing, clock gating, and platform data. No C implementation is included in this work item.

## Risks
Because this is a hardware register contract, bit or struct layout mistakes would be severe. The header references several types without including their headers, so include order matters for consumers.

## Test/Build Signals
Build validation is through any Marvell OTG source that includes this header. Runtime validation would be correct OTGSC interrupt decoding, timer behavior, and role transitions in the consuming driver.

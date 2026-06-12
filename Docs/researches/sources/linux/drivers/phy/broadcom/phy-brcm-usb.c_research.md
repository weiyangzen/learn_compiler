# Research: sources/linux/drivers/phy/broadcom/phy-brcm-usb.c

## Purpose
This file is the platform driver for Broadcom STB USB PHYs. It binds device-tree compatible strings to chip initialization functions, maps required register regions, creates USB2 and USB3 generic PHY instances, manages clocks and resets through the init ops, exposes DRD sysfs controls, and handles system suspend/resume wake behavior.

## Important APIs/data structures
The main driver state is `struct brcm_usb_phy_data`, which embeds `struct brcm_usb_init_params`, clock handles, PHY instances, init reference count, wake IRQ, PM notifier, and capability flags for EOHCI and XHCI. Per-PHY state is `struct brcm_usb_phy`, and compatible metadata is `struct match_chip_info`, containing an init function and required/optional register bank list. Important callbacks include `brcm_usb_phy_probe()`, `brcm_usb_phy_init()`, `brcm_usb_phy_exit()`, `brcm_usb_phy_xlate()`, `brcm_usb_phy_suspend()`, and `brcm_usb_phy_resume()`. The file also defines sysfs attributes `dr_mode` and `dual_select`.

## Control flow
Probe allocates state, records Broadcom family/product IDs, selects compatible data, calls the matching init function, reads `brcm,ipp`, `brcm,ioc`, `dr_mode`, `brcm,has-xhci`, and `brcm,has-eohci`, maps required register banks, creates PHYs, registers PM notification, initializes polarity, creates sysfs attributes, optionally finds `syscon-piarbctl`, powers everything down, and registers the OF PHY provider. PHY `.init` reference-counts common initialization under a mutex, enables clocks on the first user, calls common init, then runs either EOHCI or XHCI init. PHY `.exit` runs the matching uninit hook, decrements the reference count, and disables common state/clocks when the last user exits. Suspend tears down initialized PHYs and disables clocks unless wake is enabled; resume restores only the PHYs that were initialized before suspend.

## Dependencies
The driver depends on the generic PHY framework, platform device resources, OF properties, Linux clock APIs, IRQ wake support, PM notifier/sleep hooks, syscon lookup, Broadcom SoC ID helpers, and `phy-brcm-usb-init.h`. It requires memory resources named or indexed according to `node_reg_names[]` and the selected `match_chip_info`. Optional hardware features are represented by device-tree booleans and optional register/clock/IRQ resources.

## Integration points
Device-tree compatible strings such as `brcm,bcm74110-usb-phy`, `brcm,bcm4908-usb-phy`, `brcm,bcm7216-usb-phy`, `brcm,bcm7211-usb-phy`, and `brcm,brcmstb-usb-phy` select chip data. The provider exports PHYs by phandle arguments for `PHY_TYPE_USB2` and `PHY_TYPE_USB3`, with legacy numeric values 0 and 1 accepted. USB controller drivers consume these PHYs, while userspace can inspect `dr_mode` and, for DRD, write `dual_select`.

## Risks
`node_reg_names[0]` is `"crtl"`, so bindings must match this spelling or rely on the legacy index fallback for the control block. The global `brcm_usb_phy_attrs` array is modified when DRD is unsupported, which can affect multiple devices if more than one instance probes. Error paths in driver initialization can return after enabling clocks before all managed teardown paths are reached. The init reference count assumes balanced PHY init/exit calls from consumers, and PM paths must coordinate with `pm_active` to avoid double reprogramming around suspend callbacks.

## Test/build signals
Build signals include successful module compilation and OF match table export. Runtime signals include probe success with mapped resources, PHY provider lookup for USB2/USB3 phandles, correct clock enable/disable balancing across multiple consumers, working `dr_mode` and `dual_select` sysfs files, wake IRQ registration when present, and successful suspend/resume with only previously initialized PHYs restored.

# Research: sources/linux/drivers/usb/host/xhci-mtk.c

## Purpose

`xhci-mtk.c` is the MediaTek platform glue for the generic Linux xHCI host controller. It powers and resets the SSUSB/IPPC block, maps MediaTek-specific resources, configures controller quirks, attaches USB2/USB3 root hubs, and implements system/runtime PM for MediaTek SoCs.

## Important APIs/Data Structures

- `struct xhci_hcd_mtk` from `xhci-mtk.h` is the private per-controller state: device pointer, primary HCD, IPPC register mapping, clocks, regulators, disabled-port masks, wakeup syscon data, and RX FIFO quirk data.
- `xhci_mtk_probe()` and `xhci_mtk_remove()` are the `platform_driver` lifecycle entry points.
- `xhci_mtk_setup()` is installed through `struct xhci_driver_overrides` as the HCD reset/setup hook.
- `xhci_mtk_host_enable()`, `xhci_mtk_host_disable()`, and `xhci_mtk_ssusb_config()` manipulate IPPC power/reset/port registers.
- `usb_wakeup_of_property_parse()`, `usb_wakeup_set()`, and `usb_wakeup_ip_sleep_set()` handle optional `wakeup-source` plus `mediatek,syscon-wakeup`.
- `xhci_mtk_sch_init()`, `xhci_mtk_add_ep()`, `xhci_mtk_drop_ep()`, `xhci_mtk_check_bandwidth()`, and `xhci_mtk_reset_bandwidth()` are external scheduler hooks supplied by the MediaTek scheduler implementation.

## Control Flow

Probe allocates `xhci_hcd_mtk`, gets regulators/clocks/IRQs, parses device-tree flags and wakeup configuration, enables runtime PM, turns on regulators and clocks, resets the controller, creates the primary HCD, maps the `mac` and optional `ippc` resources, and calls `usb_add_hcd()`. During HCD setup, the driver resets/configures SSUSB, enables ports, applies MT8195 frame timing and RX FIFO workarounds, calls `xhci_gen_setup()`, and initializes the MediaTek bandwidth scheduler for the primary HCD. If the controller exposes separate USB3 root hub support, probe creates and registers the shared HCD.

Removal reverses registration, marks xHCI removing, clears wake IRQs, removes shared and primary HCDs, exits the scheduler, disables clocks/regulators, and tears down runtime PM. System suspend stops root-hub polling, disables the host IP, turns off clocks, and enables syscon wake. Resume disables wake, restores clocks, reenables the host IP, and restarts root-hub polling. Runtime PM delegates to the same suspend/resume paths when wakeup is enabled.

## Dependencies

This file depends on Linux platform, OF, PM runtime, wake IRQ, reset, regulator, clk, syscon/regmap, and MMIO APIs. It includes the generic xHCI core (`xhci.h`) and MediaTek private declarations (`xhci-mtk.h`). It depends on device-tree resources named `mac`, optional `ippc`, IRQs named `host` and optional `wakeup`, regulator supplies `vbus`/`vusb33`, and clock IDs `sys_ck`, `xhci_ck`, `ref_ck`, `mcu_ck`, `dma_ck`, and `frmcnt_ck`.

## Integration Points

The file registers the `xhci-mtk` platform driver for `mediatek,mt8173-xhci`, `mediatek,mt8195-xhci`, and `mediatek,mtk-xhci`. It integrates with the generic xHCI HCD through `xhci_init_driver()` and override callbacks for reset and MediaTek bandwidth operations. It stores private state as platform driver data so `hcd_to_mtk()` can recover it from USB HCD callbacks.

## Risks

IPPC register programming is SoC-sensitive: disabled-port masks, port counts, and wakeup syscon versions must match firmware descriptions. Suspend paths disable root-hub polling before IP sleep, so failures must restart polling correctly. Probe has many staged resources, making unwind ordering important. The MT8195 frame interval workaround and RX FIFO depth programming assume specific register layouts. Runtime suspend only performs full suspend when `device_may_wakeup()` is true, which means power behavior depends on wakeup policy.

## Test/Build Signals

Build coverage comes from enabling the MediaTek xHCI platform driver and its scheduler companion. Runtime signals include successful regulator/clock acquisition, `usb_add_hcd()` for USB2 and optional USB3 root hubs, wake IRQ setup logs, absence of `"clocks are not stable"` or `"ip sleep failed"` errors, and successful suspend/resume with root-hub polling restored.

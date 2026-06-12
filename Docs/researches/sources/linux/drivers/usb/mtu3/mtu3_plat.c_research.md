# Research: sources/linux/drivers/usb/mtu3/mtu3_plat.c

## Purpose
This file is the platform-driver entrypoint for the MediaTek MTU3 controller. It acquires resources, powers the shared SSUSB IP, selects host/gadget/OTG initialization, and coordinates system/runtime suspend and resume.

## Important APIs and Data Structures
It operates on `struct ssusb_mtk`, including clocks, regulator, PHY array, IPPC base, wake IRQ, role mode, port disable masks, and OTG switch state. Important helpers include `ssusb_check_clocks()`, `ssusb_rscs_init()`, `ssusb_ip_sw_reset()`, `get_ssusb_rscs()`, `mtu3_probe()`, and PM callbacks.

## Control Flow
Probe allocates `ssusb_mtk`, sets DMA mask, parses regulators/clocks/PHYs/resources/devicetree role properties, creates debugfs root, enables runtime PM, powers resources, configures wake IRQ, resets the IP, detects U3 DRD capability, forces Kconfig-only modes when needed, and initializes gadget, host, or both plus role switching. Remove reverses the selected mode, powers down resources, removes debugfs, and disables PM. Suspend stops active gadget/host paths, waits for IP sleep, powers off PHYs/clocks, and enables wake; resume reverses that sequence.

## Dependencies
The file depends on platform resources, OF, regulators, clocks, PHY framework, reset control, runtime PM, wake IRQ helpers, USB role mode parsing, and the host/gadget/dual-role helpers declared in `mtu3_dr.h`.

## Integration Points
It binds OF compatibles `mediatek,mt8173-mtu3` and `mediatek,mtu3`. It calls into `mtu3_core.c` for gadget mode, `mtu3_host.c` for xHCI host setup, `mtu3_dr.c` for role switching, and `mtu3_debugfs.c` for diagnostics.

## Risks
Power sequencing is sensitive: clocks, PHYs, regulators, reset, and IP sleep checks must be ordered correctly. Role selection combines devicetree `dr_mode` with Kconfig-forced modes, so mismatches can surprise platform descriptions. Runtime suspend returns busy if gadget mode is connected.

## Test and Build Signals
Runtime signals include successful resource acquisition, stable clock status checks, detected IP/port capabilities, correct mode-specific initialization logs, working suspend/resume with wakeup-source systems, and clean removal without leaving child xHCI or gadget state active.

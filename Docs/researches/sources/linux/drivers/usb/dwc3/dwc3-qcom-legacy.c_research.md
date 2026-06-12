# Research: sources/linux/drivers/usb/dwc3/dwc3-qcom-legacy.c

## Purpose
`dwc3-qcom-legacy.c` is the older Qualcomm DWC3 glue driver. It manages QSCRATCH registers, resets, individually acquired clocks, extcon VBUS/host notifications, interconnect bandwidth, PHY wake IRQs, and a populated `snps,dwc3` child platform device.

## Important APIs/data structures
`struct dwc3_qcom_port` stores wake IRQs and cached USB2 speed per port. `struct dwc3_qcom` stores QSCRATCH base, child DWC3 platform device, clock array, reset array, extcon state, mode, suspend flags, interconnect paths, and port table. Important helpers include `dwc3_qcom_vbus_override_enable()`, `dwc3_qcom_register_extcon()`, interconnect init/enable/disable/exit, port IRQ setup, `dwc3_qcom_suspend()`, `dwc3_qcom_resume()`, `dwc3_qcom_clk_init()`, and `dwc3_qcom_of_register_core()`.

## Control flow
Probe asserts/deasserts resets, gets/enables all parent clocks by index, maps QSCRATCH, sets up optional PHY wake IRQs, optionally selects UTMI as PIPE clock, populates the DWC3 child, initializes interconnect bandwidth, determines child `dr_mode`, enables VBUS override for non-host modes, registers extcon notifiers, enables wakeup on parent and child, and forbids runtime PM. Extcon events toggle QSCRATCH VBUS/session-valid bits and update mode. Suspend checks HS PHY L2 state, disables clocks, disables interconnects, and enables wake IRQs for host wake. Resume disables wake IRQs, restores clocks/interconnects, clears PHY L2 event bits, and marks active.

## Dependencies
Depends on OF platform population, resets, legacy indexed clock acquisition, extcon, interconnect framework, platform IRQ resources, USB HCD/root-hub inspection, runtime/system PM, and DWC3 core internals via child driver data.

## Integration points
The compatible string is `qcom,dwc3`. The wrapper owns a `snps,dwc3` child, uses child maximum speed for interconnect bandwidth, and peeks into the DWC3/xHCI root hub to choose DP/DM wake IRQ polarity per connected device speed.

## Risks
Several paths intentionally violate layering by reading DWC3/xHCI state from the wrapper. Multiport detection depends on IRQ naming. Runtime PM is enabled but forbidden after probe, so expectations differ from the modern driver. Error paths must release a child platform-device reference after depopulation. Extcon order determines whether VBUS override is active.

## Test/build signals
Build requires extcon, interconnect, reset, clock, OF, USB HCD, and PM support. Runtime signals include child creation, clock enable/disable order, interconnect bandwidth setup, correct VBUS override on extcon changes, wake IRQ polarity on low/full/high speed devices, L2 status logs, and suspend/resume with wakeup-source enabled.

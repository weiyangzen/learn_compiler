# Research: sources/linux/drivers/usb/dwc3/dwc3-qcom.c

## Purpose
`dwc3-qcom.c` is the current Qualcomm DWC3 glue driver. It integrates QSCRATCH programming, resets, bulk clocks, interconnect bandwidth, PHY wake IRQs, role/run-stop glue callbacks, and DWC3 core probing without creating a separate platform child.

## Important APIs/data structures
`struct dwc3_qcom_port` stores QUSB2, DP, DM, and SS wake IRQs plus cached USB2 speed. `struct dwc3_qcom` embeds `struct dwc3`, QSCRATCH base, clocks, resets, port table, mode, suspend flags, interconnect paths, and current role. `dwc3_qcom_glue_ops` supplies `pre_set_role` and `pre_run_stop`. Other key helpers are `dwc3_qcom_vbus_override_enable()`, interconnect init/enable/disable/exit, port IRQ setup, `dwc3_qcom_suspend()`, `dwc3_qcom_resume()`, and `dwc3_qcom_select_utmi_clk()`.

## Control flow
Probe gets reset and clock resources, cycles resets, enables clocks, derives the core MMIO and QSCRATCH subregion from the platform resource, requests optional wake IRQs, optionally selects UTMI as PIPE clock, determines initial role/mode and VBUS override, installs glue ops, fills `dwc3_probe_data`, and calls `dwc3_core_probe()` with clocks/resets ignored by the core. It then initializes interconnect paths and configures wakeup. Suspend first calls DWC3 core PM, checks HS PHY L2 state, disables clocks/interconnects, and enables host wake IRQs when allowed. Resume restores clocks/interconnects, clears QSCRATCH L2 event bits, then resumes core PM. Runtime PM uses the same wrapper/core sequencing.

## Dependencies
Depends on DWC3 internal core APIs, `glue.h`, bulk clocks, reset arrays, interconnect framework, platform IRQ resources, MMIO, runtime/system PM, USB role switch behavior inside DWC3, and USB HCD/root-hub inspection for wake polarity.

## Integration points
The compatible string is `qcom,snps-dwc3`. Unlike the legacy wrapper, this driver embeds the core instance and calls `dwc3_core_probe()` directly. Glue callbacks keep QSCRATCH VBUS override aligned with role changes and gadget run/stop transitions.

## Risks
Resource slicing around `SDM845_QSCRATCH_BASE_OFFSET` assumes the parent resource layout. Wake IRQ setup depends on single-port or multiport IRQ names. The root-hub speed lookup is a layering violation and only valid in stable host-role contexts. Role notifier logic is subtle: it toggles VBUS override based on previous and next role and runtime-resumes the wrapper while doing so.

## Test/build signals
Build needs DWC3 core internals, interconnect, reset, clock bulk, PM, and USB HCD support. Runtime signals include successful `dwc3_core_probe`, QSCRATCH mapping, interconnect bandwidth set from maximum speed, VBUS override during role changes and gadget start, wake IRQ operation in host suspend, and clean core/wrapper PM ordering.

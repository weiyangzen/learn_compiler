# Research: sources/linux/drivers/remoteproc/qcom_wcnss_iris.c

## Purpose
`qcom_wcnss_iris.c` implements the Iris radio companion device used by Qualcomm WCNSS. It creates a child device for the `iris` device-tree node, configures Iris-specific regulators and XO clock, and exposes enable/disable/remove helpers to the WCNSS remoteproc driver.

## Important APIs/Data Structures
`struct qcom_iris` embeds a `struct device`, XO clock pointer, regulator bulk array, and regulator count. `struct iris_data` maps compatible strings to regulator descriptors and whether a 48 MHz XO mode is required. Public functions are `qcom_iris_probe()`, `qcom_iris_remove()`, `qcom_iris_enable()`, and `qcom_iris_disable()`. Compatible data covers WCN3620, WCN3660, WCN3660B, and WCN3680 variants.

## Control Flow
`qcom_iris_probe()` finds the `iris` child node, allocates and initializes a standalone child `device`, matches compatible data, gets the `xo` clock, allocates and gets regulators, programs voltage/load settings, writes the XO mode result through `use_48mhz_xo`, and returns the Iris handle. `qcom_iris_enable()` enables all regulators then the XO clock, unwinding regulators on clock failure. `qcom_iris_disable()` disables the XO clock and regulators. `qcom_iris_remove()` deletes and drops the child device, whose release callback frees memory and node reference.

## Dependencies
The helper depends on Linux device model primitives, OF matching, clocks, regulator consumer APIs, and the `wcnss_vreg_info` definition from `qcom_wcnss.h`. It assumes the parent WCNSS node contains an `iris` child with compatible data and an `xo` clock.

## Integration Points
`qcom_wcnss.c` probes Iris during WCNSS probe, uses the returned `use_48mhz_xo` to program PMU XO mode, and calls enable/disable around WCNSS start. The child device owns devm-managed clock and regulator resources, keeping Iris cleanup separate from the parent WCNSS remoteproc object.

## Risks
Regulator voltage/load setter return values are ignored after regulator acquisition, so invalid constraints may only surface later. The child device is manually allocated and added; every error path must call `device_del()`/`put_device()` correctly to release the OF node. Missing `iris` child nodes fail WCNSS probe because this helper returns `-EINVAL`.

## Test/Build Signals
Build should cover OF/device/regulator/clock dependencies and confirm `kzalloc_obj()` availability. Runtime signals include matching the Iris compatible, successful `xo` clock and regulator acquisition, correct 48 MHz flag propagation, regulator/clock enable during WCNSS start, and clean device release during WCNSS remove.

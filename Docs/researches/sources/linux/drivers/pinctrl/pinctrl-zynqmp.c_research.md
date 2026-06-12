# Research: sources/linux/drivers/pinctrl/pinctrl-zynqmp.c

## Purpose
This driver provides firmware-mediated pinctrl, pinmux, and pinconf support for Xilinx ZynqMP and Versal pin controllers. Unlike the Zynq driver, it discovers pins, functions, groups, and supported relationships through platform management firmware queries at probe time.

## Important APIs and Data Structures
Important structures are `struct zynqmp_pmux_function`, `struct zynqmp_pinctrl`, and `struct zynqmp_pctrl_group`. Key callbacks are `zynqmp_pctrl_get_*()`, `zynqmp_pinmux_request_pin()`, `zynqmp_pinmux_set_mux()`, `zynqmp_pinmux_release_pin()`, `zynqmp_pinconf_cfg_get()`, `zynqmp_pinconf_cfg_set()`, and `zynqmp_pinconf_group_set()`. Discovery helpers wrap `zynqmp_pm_query_data()` requests for pin count, function count, function names, function groups, pin groups, and Versal attributes.

## Control Flow
Probe obtains the family code, prepares pin descriptors using either ZynqMP sequential MIO naming or Versal firmware attributes, queries firmware for all function and group metadata, builds group pin membership and group names, then registers the pinctrl descriptor. Pin requests and releases call firmware ownership APIs. Mux selection gets the selected group's pins and calls firmware to set the function on every pin. Pinconf get/set translates generic pinconf parameters into firmware configuration IDs and drive-strength encodings.

## Dependencies
The file depends on `linux/firmware/xlnx-zynqmp.h`, firmware query and pinctrl APIs, generic DT pinconf parsing, bitmap helpers, managed allocation, and OF compatibles `xlnx,zynqmp-pinctrl` and `xlnx,versal-pinctrl`.

## Integration Points
It integrates with the pinctrl core through standard ops and with firmware as the authoritative hardware backend. Device Tree pinctrl states use generic pinconf map parsing and then resolve into firmware-discovered function/group names. Versal support depends on `PM_QID_PINCTRL_GET_ATTRIBUTES` to distinguish LPD and PMC MIO naming.

## Risks
Firmware response shape is central: `NA_GROUP`, `RESERVED_GROUP`, maximum group sizes, and family-specific pin numbering all affect table construction. `zynqmp_pinconf_cfg_set()` logs failed per-config writes but returns `0` at the end, so callers may not see a firmware failure unless a specific branch returns early. Global `zynqmp_desc` and `family_code` make multiple-instance assumptions. Power-source set only validates against firmware readback and warns when requested IO standard differs.

## Test and Build Signals
Build validation requires the Xilinx firmware interface and DT binding constants. Runtime signals include successful firmware discovery, pin descriptor naming for both ZynqMP and Versal, state selection that drives firmware `set_function`, and pinconf get/set for slew, bias, Schmitt, drive strength, tristate, and output-enable parameters.

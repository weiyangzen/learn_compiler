# Research: sources/linux/drivers/pinctrl/pinctrl-scmi.c

## Purpose

`pinctrl-scmi.c` implements a generic pinctrl driver backed by the ARM SCMI pin control protocol. Instead of programming local MMIO registers, it translates kernel pinctrl, pinmux, and pinconf operations into SCMI protocol calls supplied by firmware.

The driver discovers pins, groups, functions, mux mappings, and settings through `struct scmi_pinctrl_proto_ops` and registers a normal kernel pinctrl device named `"scmi-pinctrl"`.

## Important APIs/Data Structures

- `struct scmi_pinctrl` is the runtime state, holding the Linux device, SCMI protocol handle, pinctrl device/descriptor, cached function array, and function count.
- The global `pinctrl_ops` points at firmware-provided SCMI pinctrl protocol operations obtained with `handle->devm_protocol_get()`.
- `pinctrl_scmi_pinctrl_ops`, `pinctrl_scmi_pinmux_ops`, and `pinctrl_scmi_pinconf_ops` expose SCMI-backed group, function, mux, pin request, and pin configuration callbacks to pinctrl core.
- `pinctrl_scmi_map_pinconf_type*()` converts Linux generic `enum pin_config_param` values to SCMI `enum scmi_pinctrl_conf_type` values, with special handling for `PIN_CONFIG_LEVEL` as input value on get and output value on set.
- `SCMI_NUM_CONFIGS` controls stack-vs-heap temporary storage for batched pinconf operations.

## Control Flow

Probe starts in `scmi_pinctrl_probe()`. It rejects missing SCMI handles and blocklisted machines, obtains SCMI pinctrl protocol ops and handle, allocates driver state, fills the pinctrl descriptor, discovers pins with `pinctrl_scmi_get_pins()`, registers and initializes pinctrl, allocates the function cache, then enables the pinctrl device.

Pin discovery asks firmware for the pin count and each pin name, building a `pinctrl_pin_desc` array owned by devres. Group and function counts/names are queried lazily through SCMI callbacks.

Function-to-group lookup caches results in `pmx->functions[selector]`. The first request asks firmware for group IDs, converts each ID to a group name, stores the allocated name array in the function entry, and returns the cached groups on later calls.

Pinmux operations pass through directly: setting a mux calls `pinctrl_ops->mux_set()`, and pin request/free call `pin_request()`/`pin_free()`.

Pinconf get maps the requested generic config to an SCMI config type, calls `settings_get_one()` for either a pin or group, converts `-EOPNOTSUPP` to pinctrl's `-ENOTSUPP`, and repacks the returned value. Pinconf set maps each config into parallel type/value arrays and calls `settings_conf()` for the pin or group. Per-pin set skips `PIN_CONFIG_PERSIST_STATE`.

## Dependencies

- Depends on the SCMI core and the SCMI pinctrl protocol definitions in `linux/scmi_protocol.h`.
- Depends on pinctrl core, pinmux, generic pinconf, pinctrl machine mappings, OF generic mapping helpers when `CONFIG_OF` is enabled, and devres allocation helpers.
- Hardware behavior, supported functions, group membership, and config semantics are delegated to SCMI firmware.

## Integration Points

- Binds as an SCMI protocol driver with ID `{ SCMI_PROTOCOL_PINCTRL, "pinctrl" }`.
- Device-tree integration uses `pinconf_generic_dt_node_to_map_all()` and `pinconf_generic_dt_free_map()` under `CONFIG_OF`.
- The driver blocklists `"fsl,imx94"`, `"fsl,imx95"`, and `"fsl,imx952"` machines, returning `-ENODEV` so another platform-specific path can own pinctrl.
- Pinctrl consumers see standard groups, functions, mux, pin request/free, and generic pinconf operations even though the backend is firmware.

## Risks

- `pinctrl_ops` is a file-scope global, not per-device state. If multiple SCMI pinctrl instances with different protocol ops were ever present, this would be fragile.
- Cached function group arrays allocated with `kcalloc()` are assigned to devres-managed `pmx->functions` entries but are not explicitly freed in this file.
- Group set does not skip `PIN_CONFIG_PERSIST_STATE`, unlike per-pin set. If firmware does not accept that generic config, group-level application can fail where pin-level application ignores it.
- The driver trusts SCMI firmware for counts, names, group IDs, and config support. Firmware bugs can surface as missing names, invalid group arrays, or inconsistent `-EOPNOTSUPP` behavior.
- Mapping `PIN_CONFIG_DRIVE_STRENGTH_UA` to `SCMI_PIN_DRIVE_STRENGTH` loses the unit distinction unless the SCMI firmware contract handles it externally.

## Test/Build Signals

- Build coverage requires SCMI protocol support and pinctrl generic config support.
- Probe tests should cover missing handle, blocklisted machine, protocol acquisition failure, zero/invalid firmware counts, pin name discovery errors, successful register/init, function cache allocation, and `pinctrl_enable()`.
- Functional tests should mock or exercise SCMI firmware responses for group count/name/pins, function count/name/groups, mux set, pin request/free, pin/group config get/set, unsupported configs, heap allocation path for more than four configs, and `PIN_CONFIG_LEVEL` get/set translation.

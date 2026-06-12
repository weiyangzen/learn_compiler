# Research: sources/linux/include/media/v4l2-fwnode.h

## Purpose
`v4l2-fwnode.h` declares the V4L2 firmware-node parsing API for endpoints, bus configuration, graph links, connector descriptions, and camera device properties. It translates firmware properties into V4L2 media-bus and connector structures used by sensor, bridge, and subdevice drivers.

## Important APIs/Data Structures
`struct v4l2_fwnode_endpoint` contains a generic `fwnode_endpoint`, V4L2 media bus type, bus-specific configuration union, and dynamically allocated link-frequency data. `struct v4l2_fwnode_device_properties` stores camera orientation and rotation, initialized with `V4L2_FWNODE_PROPERTY_UNSET` when unset. `struct v4l2_fwnode_link` stores local/remote node references and port/endpoint IDs.

Connector support uses `enum v4l2_connector_type`, `struct v4l2_connector_link`, `struct v4l2_fwnode_connector_analog`, and `struct v4l2_fwnode_connector`. Bus typing is exposed through `enum v4l2_fwnode_bus_type`, mapping firmware bus-type values to V4L2 bus types.

## Control Flow
Drivers parse endpoints with `v4l2_fwnode_endpoint_parse()` for fixed-size properties or `v4l2_fwnode_endpoint_alloc_parse()` for variable-size properties such as link frequencies, then release allocated data with `v4l2_fwnode_endpoint_free()`. Link parsing takes references to local and remote nodes and requires `v4l2_fwnode_put_link()`. Connector parsing initializes connector metadata, and links are added separately before final cleanup with `v4l2_fwnode_connector_free()`.

## Dependencies
The header depends on Linux errno, fwnode, list, and types headers plus `media/v4l2-mediabus.h`. It uses `struct device`, `struct fwnode_handle`, media-bus config structures, and V4L2 TV standard IDs.

## Integration Points
It integrates firmware descriptions with V4L2 media-bus setup, async subdevice graph construction, connector graph creation, and control creation for camera orientation/rotation through `v4l2_ctrl_new_fwnode_properties()` in `v4l2-ctrls.h`.

## Risks
The endpoint parser can guess bus type for old bindings, but the header explicitly warns new drivers and bindings must not rely on guessing. Callers must zero or otherwise initialize endpoint structures before parsing, validate `bus_type` after automatic parsing, and free variable-size allocations. Link parsing takes node references that must be dropped. Connector links combine memory allocation and fwnode references, making cleanup mandatory on partial failure.

## Test/Build Signals
Runtime signals include correct parsing of explicit bus-type properties, `-ENXIO` on mismatched bus types, `-EPROBE_DEFER` for NULL fwnodes, released link-frequency allocations, balanced node references, valid connector link counts, and `-EINVAL` on invalid orientation/rotation properties.

# Research: sources/linux/drivers/media/v4l2-core/v4l2-fwnode.c

## Purpose
This file parses firmware-node graph bindings and common camera/connector properties into V4L2 data structures. It supports Device Tree, ACPI, and software-node style fwnodes for endpoints, links, analog connectors, orientation/rotation properties, and sensor-related async dependencies such as flashes and focus lenses.

## Important APIs/data structures
- The `buses[]` conversion table maps `enum v4l2_fwnode_bus_type` to `enum v4l2_mbus_type` and human-readable names.
- `v4l2_fwnode_endpoint_parse()` fills a `struct v4l2_fwnode_endpoint` from endpoint properties.
- `v4l2_fwnode_endpoint_alloc_parse()` additionally allocates and reads `link-frequencies`.
- `v4l2_fwnode_endpoint_free()` releases allocated endpoint arrays.
- `v4l2_fwnode_parse_link()` and `v4l2_fwnode_put_link()` manage local/remote endpoint link references.
- `v4l2_fwnode_connector_parse()`, `v4l2_fwnode_connector_add_link()`, and `v4l2_fwnode_connector_free()` parse connector nodes and their graph links.
- `v4l2_fwnode_device_parse()` reads common device orientation and rotation.
- `v4l2_async_register_subdev_sensor()` creates a sensor notifier, parses referenced privacy LED, flash LED, and lens-focus devices, registers the notifier, and then registers the sensor subdev.

## Control flow
Endpoint parsing first determines a declared firmware bus type, checks it against any caller-specified media-bus type, then dispatches to bus-specific parsers. CSI-2 parsing handles data lanes, clock lane, lane polarities, C-PHY line orders, default lane mapping, duplicate-lane fallback, and noncontinuous clock. Parallel/BT.656 parsing reads polarity, pclk sampling, bus width, data shift, sync-on-green, data-enable, and master/slave flags, then infers parallel versus BT.656 when the bus type was unknown. CSI-1/CCP2 parsing reads clock/data lane and strobe properties.

Link parsing uses fwnode graph helpers to read the local endpoint id/port, take the local port parent, fetch the remote endpoint, and take the remote port parent. Connector parsing finds the connector node on either the local or remote side, maps the `compatible` string to a V4L2 connector type, copies label/name state, parses analog TV standards, and can append links by parsing remote connector endpoints.

Sensor async registration allocates a subdev notifier, initializes it for the sensor, grabs a privacy LED, parses common referenced devices, registers the notifier, then registers the subdev. ACPI references with integer arguments use helper traversal through child nodes matching properties such as `port` and `endpoint`.

## Dependencies
This file depends on Linux fwnode/property/graph APIs, ACPI detection, V4L2 async notifier APIs, V4L2 subdev APIs, and private subdev helpers for privacy LEDs. It also uses media bus configuration structures from V4L2 fwnode headers.

## Integration points
Sensor, bridge, receiver, and connector drivers call these helpers while probing firmware-described media graphs. The output structures feed async subdev matching, media graph construction, bus configuration, and connector metadata exposed to userspace. `v4l2-flash-led-class.c`-created flash subdevs can be discovered through the sensor reference parsing here.

## Risks
Firmware parsing is compatibility-sensitive: missing lane maps trigger defaults, duplicate lanes trigger fallback, and invalid counts return errors. ACPI reference traversal is complex because references target devices plus integer path selectors rather than arbitrary child nodes. Link reference ownership requires callers to invoke `v4l2_fwnode_put_link()` and connector free helpers. The source snapshot shows suspicious duplicate braces in the CSI-2 lane-polarities block and a duplicated brace in an ACPI comment example; the former would be a build risk if present in the compiled tree.

## Test/build signals
Build coverage depends on property/fwnode, ACPI, V4L2 async, and subdev internals. Runtime tests should include DT and ACPI endpoints for CSI-2 D-PHY, CSI-2 C-PHY, CSI-1/CCP2, parallel, BT.656, unknown-bus inference, link-frequency allocation/free, connector parsing, orientation/rotation validation, and sensor async references for flash LEDs and lens focus devices.

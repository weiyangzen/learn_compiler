# Research: sources/linux/drivers/video/fbdev/omap2/omapfb/dss/dss-of.c

## Purpose
This file provides small OF graph helpers for the OMAP DSS subsystem. It resolves a DSS port node's parent device, extracts a port number, and finds the DSS source output connected to the first endpoint of a device-tree node.

## Important APIs/Data Structures
`dss_of_port_get_parent_device()` walks up from a port node looking for a parent with a `compatible` property. `dss_of_port_get_port_number()` reads the port `reg` property and defaults to zero. `omapdss_of_find_source_for_first_ep()` is exported with `EXPORT_SYMBOL_GPL` and returns the `omap_dss_device` source connected to endpoint 0 or an error pointer.

## Control Flow
Parent lookup returns `NULL` for a missing port, otherwise checks at most two ancestors for a `compatible` property. Port-number lookup treats absent `reg` as port 0. Source lookup obtains endpoint 0, gets its remote port, asks omapdss to find an output registered for that port node, drops temporary OF references, and returns `-EINVAL` for malformed graph data or `-EPROBE_DEFER` when the source output is not registered yet.

## Dependencies
The file depends on Linux OF and OF graph helpers, omapfb DSS public output lookup APIs, and declarations in `dss.h`.

## Integration Points
Panel or bridge drivers can call `omapdss_of_find_source_for_first_ep()` during probe to locate their upstream DSS output. DPI and DSI output registration paths associate outputs with OF ports elsewhere, making the final `omap_dss_find_output_by_port_node()` lookup meaningful.

## Risks
The parent search is intentionally shallow, so unusual graph nesting beyond two levels may not resolve. A missing `reg` property silently maps to port 0, which is convenient for legacy bindings but can hide malformed multi-port graphs. Probe deferral depends on callers handling `ERR_PTR(-EPROBE_DEFER)` correctly.

## Test and Build Signals
Build with OF graph support and omapdss exports. Runtime tests should cover nodes with and without `reg`, missing endpoints, missing remote ports, source not yet probed, and successful source discovery after the upstream output registers.

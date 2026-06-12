# Research: sources/linux/drivers/acpi/mipi-disco-img.c

## Purpose
This file implements ACPI MIPI DisCo for Imaging support. It parses CSI-2 serial-bus resource descriptors from `_CRS`, combines them with MIPI imaging properties from `_DSD`, and synthesizes software-node graphs compatible with the Linux firmware graph model used by camera/media drivers.

## Important APIs/Data Structures
- `struct crs_csi2_connection` stores one `_CRS` CSI-2 connection, including copied ACPI resource data and the remote endpoint handle.
- `struct crs_csi2` stores all connection data and eventual software nodes for one device handle.
- Discovery helpers include `parse_csi2_resource()`, `acpi_mipi_add_crs_csi2()`, and `acpi_mipi_check_crs_csi2()`.
- Graph-construction helpers include `alloc_crs_csi2_swnodes()`, `extract_crs_csi2_conn_info()`, `prepare_crs_csi2_swnodes()`, and `init_crs_csi2_swnodes()`.
- Public lifecycle entry points are `acpi_mipi_scan_crs_csi2()`, `acpi_mipi_init_crs_csi2_swnodes()`, `acpi_mipi_crs_csi2_cleanup()`, and on x86 `acpi_graph_ignore_port()`.

## Control Flow
- During early namespace scanning, callers use `acpi_mipi_check_crs_csi2(handle)` to inspect `_CRS` and cache any CSI-2 serial-bus descriptors found for that ACPI handle.
- `acpi_mipi_scan_crs_csi2()` then walks the cached graph, counts port references, creates missing remote-endpoint placeholders, allocates software-node storage for every participant, and sets up the cross-linked endpoint properties.
- Once actual `struct acpi_device` objects exist, `acpi_mipi_init_crs_csi2_swnodes()` enriches each software-node group with `_DSD` properties such as clock/data lanes, polarities, link frequencies, flash current limits, and optional rotation from `_PLD`, then registers the node group and attaches it as the ACPI device's secondary firmware node.
- `acpi_mipi_crs_csi2_cleanup()` frees any temporary objects not transferred to devices.
- On some Dell x86 systems, `acpi_graph_ignore_port()` suppresses broken ACPI port nodes for IPU/VSC-related devices using DMI and path-name heuristics.

## Dependencies
- ACPI resource parsing, handle-data attachment, namespace name/path helpers, and `_PLD` access.
- Software-node and firmware-node property APIs.
- V4L2 firmware graph conventions and CSI-2 bus type constants.
- DMI and x86 CPU matching for the Dell quirk path.

## Integration Points
- Camera/media drivers consume the resulting software-node graph as if it had been authored directly in the firmware graph format.
- ACPI scan code must call the discovery, scan, init, and cleanup entry points in the right phases; comments explicitly require `acpi_scan_lock` during the graph-build phase.
- The implementation bridges ACPI-native MIPI descriptions to generic kernel fwnode consumers without requiring special handling in downstream camera drivers.

## Risks
- Memory sizing and graph assembly are nontrivial; the code defends against overflow and missing remote endpoints, but failures can silently drop parts of the graph.
- Property import is best effort. Missing or malformed `_DSD` port data produces partial node definitions rather than hard failure.
- The design assumes global coordination across all collected CSI-2 connections before registration; calling the phases out of order would break endpoint linking.
- The Dell quirk uses string-pattern matching on ACPI paths, which is intentionally narrow but inherently heuristic.

## Test/Build Signals
- Build success depends on media/V4L2 fwnode support plus ACPI software-node infrastructure.
- Runtime validation is that camera-related ACPI devices gain secondary software nodes with consistent port/endpoint graph data.
- Informational/debug messages about unknown PHY types, oversized lane data, or software-node registration failure are direct signals of firmware quality problems.

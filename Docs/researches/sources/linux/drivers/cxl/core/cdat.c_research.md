# Research: sources/linux/drivers/cxl/core/cdat.c

## Purpose
Parses CXL CDAT performance tables and converts them into endpoint/switch/region QoS and shared-upstream-bandwidth information for the CXL core.

## Important APIs/data structures
- `struct dsmas_entry`: temporary representation of DSMAS-derived DPA ranges plus coordinate/QoS data.
- CDAT parsers: `cdat_dsmas_handler()`, `cdat_dslbis_handler()`, and `cdat_sslbis_handler()`.
- Public entry points `cxl_endpoint_parse_cdat()`, `cxl_switch_parse_cdat()`, and `cxl_region_shared_upstream_bandwidth_update()`.
- Bandwidth aggregation helpers: `cxl_endpoint_gather_bandwidth()`, `cxl_switch_gather_bandwidth()`, `cxl_rp_gather_bandwidth()`, and `cxl_hb_gather_bandwidth()`.
- Coordinate combiner `cxl_coordinates_combine()`.

## Control flow
Endpoint parsing loads DSMAS ranges into an xarray, overlays DSLBIS latency/bandwidth values, combines them with endpoint link coordinates, derives QoS classes through root callbacks, and copies the resulting performance data into memdev partitions. Switch parsing handles SSLBIS entries and stores downstream-port coordinates. Region bandwidth recomputation walks from endpoint decoders upward through switches, root ports, and host bridges, repeatedly combining minima for shared links and summing aggregated bandwidth into region-level coordinates. Several temporary xarrays are allocated and freed as the walk ascends the hierarchy.

## Dependencies
- ACPI CDAT table parsing.
- CXL core, memdev, PCI, and region types.
- Linux xarray and range/resource helpers.

## Integration points
- Exports endpoint and switch CDAT parsing entry points in the `"CXL"` namespace.
- Relies on `cxl_root->ops.qos_class`, which is supplied by ACPI code in this subset.
- Updates memdev partition perf data and region access coordinates used elsewhere in the CXL stack.

## Risks
- Malformed or incomplete CDAT data quietly disables portions of perf accounting.
- Asymmetric topologies are explicitly rejected for bandwidth updates, leaving coordinates unchanged.
- The logic is multi-stage and data-structure-heavy; mistakes in xarray lifetimes or topology assumptions would skew QoS/bandwidth reporting rather than cause obvious failures.

## Test/build signals
- Build signal is unconditional inclusion in `cxl_core-y`.
- Runtime signals are exported parser calls, debug logs for malformed tables, and updated memdev/region performance coordinates.
- No dedicated tests exist in this file.

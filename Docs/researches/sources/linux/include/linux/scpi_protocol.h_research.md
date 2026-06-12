# Research: sources/linux/include/linux/scpi_protocol.h

## Purpose
This header defines the in-kernel interface for the older ARM SCPI protocol. It lets platform clients query and control SCP-provided clocks, DVFS operating points, sensors, and device power states through a single `struct scpi_ops` table.

## Important APIs/Data Structures
`struct scpi_opp` stores one operating point as frequency and millivolts. `struct scpi_dvfs_info` exposes the number of OPPs, transition latency, and an OPP array. `enum scpi_sensor_class` classifies sensor units, and `struct scpi_sensor_info` describes a sensor ID, class, trigger type, and name. `struct scpi_ops` is the central API, with callbacks for version discovery, clock range/value operations, DVFS index and OPP handling, device-domain mapping, sensor capability and readings, and power-state get/set.

## Control Flow
Clients call `get_scpi_ops()` to obtain the operation table. If `CONFIG_ARM_SCPI_PROTOCOL` is reachable, this returns the real provider table; otherwise the inline fallback returns `NULL`. Callers are expected to check for `NULL`, map a device to an SCPI domain when needed, then call the specific clock, DVFS, sensor, or power callback.

## Dependencies
The file includes only `linux/types.h` directly, while several callback signatures rely on forward-declared kernel types such as `struct device` from included context. It is gated by `IS_REACHABLE(CONFIG_ARM_SCPI_PROTOCOL)`.

## Integration Points
The API is used by platform clock, cpufreq/OPP, sensor, and power-management clients that still target SCPI firmware rather than SCMI. It bridges generic kernel subsystems to an SCP firmware message protocol.

## Risks
The API exposes raw function pointers with minimal type-level capability metadata, so callers must handle absent providers and callback failures carefully. OPP arrays are returned by pointer, so lifetime is owned by the SCPI provider. SCPI is older than SCMI; new platforms should avoid assuming it has feature parity.

## Test/Build Signals
Expected build behavior is a real `get_scpi_ops()` declaration when SCPI is enabled and a `NULL` stub otherwise. Runtime validation is visible through client probe decisions, successful domain mapping, populated OPP tables, and sensor or clock command return codes.

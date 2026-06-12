# Research: sources/linux/include/linux/firmware/samsung/exynos-acpm-protocol.h

## Purpose
This header exposes a compact Exynos ACPM protocol handle for firmware-mediated DVFS and PMIC operations. It lets client drivers obtain an ACPM instance and call typed operation tables without knowing the transport internals.

## Important APIs/Data Structures
- `struct acpm_dvfs_ops` provides `set_rate()` and `get_rate()` callbacks keyed by ACPM channel id and clock id.
- `struct acpm_pmic_ops` provides register read, bulk read, write, bulk write, and masked update callbacks using type/register/channel fields.
- `struct acpm_ops` groups DVFS and PMIC operation sets.
- `struct acpm_handle` owns the operation table for an initialized protocol instance.
- `devm_acpm_get_by_node()` returns a managed handle for a device-tree node when `CONFIG_EXYNOS_ACPM_PROTOCOL` is enabled, otherwise `NULL`.

## Control Flow
Client drivers request an ACPM handle for a firmware node, select the appropriate channel id, and invoke either DVFS or PMIC callbacks through `handle->ops`. The callback implementation performs the actual firmware exchange outside this header.

## Dependencies
The header uses Linux fixed-width types and forward declarations for `struct acpm_handle`, `struct device_node`, and `struct device`.

## Integration Points
It is a provider/consumer contract between Samsung ACPM protocol firmware support and Exynos clock, regulator, or PMIC-facing drivers. The managed getter binds the handle lifetime to the requesting device.

## Risks
The disabled-configuration fallback returns `NULL`, not an error pointer, so consumers must test for a missing handle before dereferencing. Callback tables may be partially implemented depending on firmware support. Incorrect channel, register, or clock ids can result in firmware errors or silent access to the wrong resource.

## Test/Build Signals
Compile both enabled and disabled ACPM configurations. Runtime signals include successful handle acquisition, non-NULL callback tables, DVFS rate round-trips, PMIC register read/write return codes, and graceful behavior when the getter returns `NULL`.

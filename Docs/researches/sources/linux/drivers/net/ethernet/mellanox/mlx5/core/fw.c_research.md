# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/fw.c

## Purpose
`fw.c` contains mlx5 firmware-facing helpers for adapter identity, HCA capability discovery, HCA init/teardown, firmware flashing through the `mlxfw` framework, and firmware version querying.

## Important APIs/Data Structures
Identity and capability APIs include `mlx5_query_board_id()`, `mlx5_core_query_vendor_id()`, and `mlx5_query_hca_caps()`. HCA lifecycle APIs include `mlx5_cmd_init_hca()`, `mlx5_cmd_teardown_hca()`, `mlx5_cmd_force_teardown_hca()`, and `mlx5_cmd_fast_teardown_hca()`.

Firmware update support is built around MCC/MCDA/MCQI/MCQS register helpers and `struct mlx5_mlxfw_dev`, which wraps `struct mlxfw_dev`. `mlx5_mlxfw_dev_ops` maps generic firmware-flashing operations to mlx5 register operations. Public firmware APIs include `mlx5_firmware_flash()` and `mlx5_fw_version_query()`.

## Control Flow
Capability discovery starts with general caps and conditionally queries more capability spaces based on advertised bits: port selection, general2, Ethernet offloads, IPoIB enhanced offloads, ODP, atomics, RoCE, flow tables, e-switch, QoS, device memory, events, TLS, emulation, IPsec, crypto, MACsec, virtualization, SHAMPO, advanced RDMA, and PSP.

Firmware flashing first verifies required MCAM register support, then delegates to `mlxfw_firmware_flash()` through callbacks. The callbacks lock an update handle, query component caps, send component-update commands, stream data blocks through MCDA, verify, activate, poll FSM state, optionally reactivate through MIRC, cancel, and release.

Version querying finds the boot image component by scanning MCQS entries, reads the running MCQI version, checks whether a pending image exists from MCQS state, and reads the stored pending version if applicable.

## Dependencies
The file depends on mlx5 command execution, register access, capability macros, e-switch capability checks, the `mlxfw` subsystem, firmware blobs, and mlx5 timeout helpers.

## Integration Points
Device bring-up calls capability and HCA init paths. Devlink/ethtool firmware flashing paths call `mlx5_firmware_flash()`. Firmware reset and health code share the HCA teardown helpers and NIC-state helpers exposed elsewhere.

## Risks
Capability discovery is order-sensitive because later capability queries depend on earlier advertised bits. Fast teardown waits for NIC interface state and must handle PCI channel offline. Firmware flashing relies on strict register support and state-machine sequencing; wrong alignment, component index, or handle state can leave updates busy or failed.

## Test/Build Signals
Build signals include command/register IFC layout consistency. Runtime signals include warnings for unsupported flashing/query operations, inability to find boot image component, failed running/pending version reads, and teardown timeout or PCI-offline errors.

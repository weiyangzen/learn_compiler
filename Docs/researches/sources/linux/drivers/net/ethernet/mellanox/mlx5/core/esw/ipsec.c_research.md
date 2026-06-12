# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/esw/ipsec.c

## Purpose
`ipsec.c` manages devlink-controlled IPsec offload capabilities for mlx5 E-Switch VF vports. It queries and sets generic IPsec offload, crypto offload, packet/full offload, and supporting auxiliary capabilities on other functions.

## Important APIs/Data Structures
- `mlx5_esw_ipsec_vf_offload_get()` reads generic, crypto, and packet offload state into `vport->info`.
- `mlx5_esw_ipsec_vf_crypto_offload_supported()` and `_packet_offload_supported()` validate firmware/hardware support.
- `mlx5_esw_ipsec_vf_crypto_offload_set()` and `_packet_offload_set()` enable or disable specific offload types.
- Internal enum `esw_vport_ipsec_offload` distinguishes crypto versus packet offload.

## Control Flow
Query first checks generic offload support and `vhca_resource_manager`, then reads the other function general cap and, if enabled, IPsec caps. Set paths reject PF vports, optionally set Ethernet auxiliary crypto caps, enable generic IPsec before enabling a specific type, and disable the specific type before re-querying state to decide whether generic IPsec can also be disabled. Support checks validate old-firmware detection, DEK support, SWP/insert trailer needs for crypto, and receive decap support for packet offload.

## Dependencies
- Includes mlx5 device/vport headers, `mlx5_core.h`, and `eswitch.h`.
- Uses other-function capability query/set commands and HCA capability layouts for general, IPsec, Ethernet offloads, flow table, and flow table NIC TX caps.
- Devlink port function IPsec ops in `devlink_port.c` call into this capability layer.

## Integration Points
- `vport->info.ipsec_crypto_enabled` and `ipsec_packet_enabled` are maintained here for devlink state reporting.
- Generic IPsec capability is shared by crypto and packet offload and is only disabled when both are off.
- Crypto offload additionally toggles Ethernet `insert_trailer`.

## Risks
- `mlx5_esw_ipsec_vf_crypto_offload_supported()` leaves `err` unchanged when SWP is absent, so the current code appears to return success even if the capability bit is false.
- Enabling generic IPsec can succeed and enabling the specific type can fail, leaving generic capability enabled.
- Disabling crypto auxiliary caps is attempted before generic/specific disable sequencing; partial failures may leave auxiliary state inconsistent.
- All other-function capability accesses depend on firmware support and may fail differently across device generations.

## Test/Build Signals
- Build with `CONFIG_XFRM_OFFLOAD` devlink ops using these functions.
- Test devlink port function IPsec crypto and packet get/set on VF vports, including unsupported PF attempts.
- Validate generic IPsec cap behavior when enabling both types then disabling one at a time.
- Hardware/firmware logs and devlink extacks should expose capability query/set failures.

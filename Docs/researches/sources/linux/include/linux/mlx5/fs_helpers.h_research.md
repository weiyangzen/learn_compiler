# Research: sources/linux/include/linux/mlx5/fs_helpers.h

## Purpose
This header provides inline helpers for recognizing outer IPv4 and IPv6 flow matches in mlx5 flow-steering match criteria. It abstracts the hardware capability difference between devices that match `outer_ip_version` directly and devices that require ethertype matching.

## Important APIs/Data Structures
`MLX5_FS_IPV4_VERSION` and `MLX5_FS_IPV6_VERSION` define the expected IP version values. `_mlx5_fs_is_outer_ipv_flow()` performs the shared check for a requested version. Public wrappers `mlx5_fs_is_outer_ipv4_flow()` and `mlx5_fs_is_outer_ipv6_flow()` call the shared helper with version 4 or 6.

The helpers operate on `struct mlx5_core_dev *mdev`, match criteria words, and match value words. They use the firmware `fte_match_param` and `fte_match_set_lyr_2_4` layouts through `MLX5_ADDR_OF()` and `MLX5_GET()`.

## Control Flow
The shared helper first checks whether NIC RX flow tables support matching `outer_ip_version`. If not, it maps the requested version to `ETH_P_IP` or `ETH_P_IPV6`, requires the ethertype mask to be `0xffff`, and requires the ethertype value to match. If direct IP-version matching is supported, it requires an IP-version mask of `0xf` and a value equal to the requested version. Unsupported version inputs return false.

## Dependencies
The header depends on `linux/mlx5/mlx5_ifc.h` for firmware match layouts and capability macros. It also relies on `struct mlx5_core_dev`, `MLX5_CAP_FLOWTABLE_NIC_RX()`, Ethernet protocol constants `ETH_P_IP` and `ETH_P_IPV6`, and standard boolean/integer kernel types from includers.

## Integration Points
Flow-steering code can use these helpers before deciding whether a rule represents an outer IPv4 or IPv6 flow. They integrate directly with the match criteria/value arrays used by `struct mlx5_flow_spec` in `fs.h`, and they hide whether the device exposes IP-version matching or only ethertype matching.

## Risks
These helpers only inspect outer headers and only the NIC RX capability for `outer_ip_version`; callers using other table types must ensure the same capability assumption is valid for their path. Partial masks are treated as non-matches, so broader wildcard rules will return false. If callers pass arrays that are not formatted as `fte_match_param`, the field extraction macros will read meaningless data.

## Test/Build Signals
Build signals include successful inclusion alongside flow steering users with firmware layout macros available. Runtime or unit-style signals include true results for exact IPv4 and IPv6 outer-header matches on devices with direct IP-version support, true results for exact ethertype matches on devices without it, and false results for wildcard, partial-mask, wrong-version, or unsupported-version inputs.

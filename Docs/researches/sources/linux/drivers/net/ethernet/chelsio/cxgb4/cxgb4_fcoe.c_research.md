# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb4/cxgb4_fcoe.c

## Purpose
`cxgb4_fcoe.c` implements the optional Fibre Channel over Ethernet offload hooks for cxgb4. It validates supported FCoE frame SOF/EOF markers and toggles netdev FCoE CRC and MTU offload features when the feature is enabled or disabled.

## Important APIs/Data Structures
- `cxgb_fcoe_sof_eof_supported()` checks the FCoE header SOF byte and the final EOF byte in an skb.
- `cxgb_fcoe_enable()` enables `NETIF_F_FCOE_CRC` on `netdev->features` and `vlan_features`, sets `netdev->fcoe_mtu`, notifies feature changes, and sets `CXGB_FCOE_ENABLED`.
- `cxgb_fcoe_disable()` clears the enabled flag and reverses the netdev feature changes.
- `struct cxgb_fcoe` from the header is accessed through `port_info.fcoe`.

## Control Flow
All code is compiled only under `CONFIG_CHELSIO_T4_FCOE`. SOF/EOF validation reads `struct fcoe_hdr` from the skb network header, accepts only `FC_SOF_I3` or `FC_SOF_N3`, copies the last skb byte as EOF, and accepts only `FC_EOF_N` or `FC_EOF_T`. Enable rejects T4 chips and adapters that have not completed full initialization, then updates netdev feature flags and records enabled state. Disable requires the enabled flag and then clears the offload feature state.

## Dependencies
The file depends on SCSI Fibre Channel/FCoE headers for frame constants and `struct fcoe_hdr`, and on `cxgb4.h` for `struct adapter`, `struct port_info`, chip checks, initialization flags, and device logging. It uses Linux skb helpers, netdev feature flags, and `netdev_features_change()`.

## Integration Points
FCoE enable/disable functions are declared in `cxgb4_fcoe.h` for callers in the broader driver or FCoE stack. Netdev feature changes integrate with the kernel networking feature negotiation path. The SOF/EOF validator is intended for transmit/offload paths that must reject unsupported FCoE frame framing before handing work to hardware.

## Risks
Enable is intentionally unavailable on T4 and before full initialization; callers must handle `-EINVAL`. `cxgb_fcoe_sof_eof_supported()` assumes the skb network header points to an FCoE header and that the final byte can be copied; malformed skb layout would lead to rejection or unexpected logging. Feature toggling updates both base and VLAN features, so missed disable paths could leave advertised offloads inconsistent with `port_info.fcoe.flags`.

## Test/Build Signals
Build coverage requires `CONFIG_CHELSIO_T4_FCOE`; disabled builds omit the functions. Runtime signals include successful enable on supported initialized non-T4 adapters, `NETIF_F_FCOE_CRC` visible in netdev features, disable clearing the feature, and SOF/EOF validation accepting I3/N3 plus N/T combinations while logging unsupported markers.

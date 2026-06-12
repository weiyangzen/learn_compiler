# Research: sources/linux/drivers/scsi/cxgbi/cxgb3i/cxgb3i.h

## Purpose
`cxgb3i.h` provides T3-specific constants, CPL handler declaration, netdev private IPv4 helpers, and no-RSS CPL structure variants used by the Chelsio T3 iSCSI offload driver.

## Important APIs/Data Structures
- `CXGB3I_SCSI_HOST_QDEPTH` sets the SCSI host queue depth to 1024.
- `CXGB3I_MAX_LUN` caps LUN support at 512 for HBA registration.
- `ISCSI_PDU_NONPAYLOAD_MAX` describes maximum non-payload PDU overhead from iSCSI header, AHS, and digests.
- `CXGB3I_TX_HEADER_LEN` defines required skb TX headroom for `tx_data_wr` plus `sge_opaque_hdr`.
- `cxgb3i_cpl_handlers[NUM_CPL_CMDS]` is declared for registration with the T3 client.
- `cxgb3i_get_private_ipv4addr()` and `cxgb3i_set_private_ipv4addr()` access Chelsio T3 `port_info` private iSCSI address storage.
- `struct cpl_iscsi_hdr_norss` and `struct cpl_rx_data_ddp_norss` model CPL payloads used when parsing coalesced iSCSI receive data without RSS headers.

## Control Flow
The header contributes inline control only for private IPv4 address access. Setting an address toggles `pi->iscsic.flags`, stores `iscsi_ipv4addr`, and copies the netdev MAC into the iSCSI config when a nonzero address is set. Receive parsing in `cxgb3i.c` copies bytes into the no-RSS CPL structs to interpret PDU length, TCP sequence, digest, and DDP status.

## Dependencies
- Requires T3 Ethernet driver types such as `struct port_info`, `cxgb3_cpl_handler_func`, `NUM_CPL_CMDS`, `struct tx_data_wr`, and `struct sge_opaque_hdr`.
- Requires iSCSI constants like `ISCSI_MAX_AHS_SIZE` and `ISCSI_DIGEST_SIZE`.
- Requires networking types such as `struct net_device` and `ETH_ALEN`.

## Integration Points
- Included by `cxgb3i.c` after T3 and firmware headers, so the required types are already visible.
- The CPL handler array is installed in the `cxgb3_client`.
- Private IPv4 helpers are used during adapter open and active connection setup to synchronize user-configured HBA addresses with T3 netdev state.

## Risks
- The inline helpers cast `netdev_priv()` directly to `struct port_info`; layout changes in the T3 driver would break this header.
- The no-RSS structs must match hardware CPL byte layout exactly; field-size or endian mistakes would corrupt receive PDU interpretation.
- `ISCSI_PDU_NONPAYLOAD_MAX` is distinct from `ISCSI_PDU_NONPAYLOAD_LEN` used in `cxgb3i.c`, so maintainers must avoid confusing max overhead with current negotiated overhead.

## Test/Build Signals
- Build succeeds only when included after the appropriate T3 and iSCSI headers.
- Runtime validation includes successful private IPv4 address propagation and correct parsing of iSCSI receive completions with DDP status and digest fields.

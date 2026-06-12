# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb4/cxgb4_fcoe.h

## Purpose
`cxgb4_fcoe.h` declares the optional cxgb4 FCoE offload interface. It provides checksum offset constants, the per-port FCoE state flag container, and prototypes for enabling, disabling, and validating FCoE offload support when `CONFIG_CHELSIO_T4_FCOE` is enabled.

## Important APIs/Data Structures
- `CXGB_FCOE_TXPKT_CSUM_START` and `CXGB_FCOE_TXPKT_CSUM_END` define transmit checksum positioning constants for FCoE packets.
- `CXGB_FCOE_ENABLED` marks an enabled FCoE offload state in the per-port flag byte.
- `struct cxgb_fcoe` stores the FCoE `flags` byte embedded in `struct port_info`.
- `cxgb_fcoe_enable()`, `cxgb_fcoe_disable()`, and `cxgb_fcoe_sof_eof_supported()` are the public FCoE helper functions.

## Control Flow
When the FCoE Kconfig option is enabled, including code can call the declared helpers and store state in `struct cxgb_fcoe`. When the option is disabled, this header exposes no fallback stubs, so users must compile FCoE-dependent calls only under the same configuration guard.

## Dependencies
The prototypes use `struct net_device`, `struct adapter`, and `struct sk_buff` from kernel networking and cxgb4 contexts. The implementation depends on `cxgb4_fcoe.c`, SCSI FCoE constants, and netdev feature flags.

## Integration Points
`struct cxgb_fcoe` is part of per-port cxgb4 state, while the helper declarations let other driver paths toggle FCoE offload and validate frames. The checksum constants are intended for cxgb4 transmit descriptor construction for FCoE packets.

## Risks
The absence of disabled-build stubs means callers must be guarded by `CONFIG_CHELSIO_T4_FCOE`. The state structure is intentionally small, so future FCoE state expansion would require changing `struct port_info` consumers. Checksum offset constants must stay aligned with the hardware transmit packet format used by the transmit path.

## Test/Build Signals
Build validation should cover FCoE enabled and disabled configurations to ensure callers are properly guarded. Runtime signals for enabled builds include successful calls into `cxgb_fcoe_enable()`, feature flag changes on the netdev, and correct `CXGB_FCOE_ENABLED` state transitions.

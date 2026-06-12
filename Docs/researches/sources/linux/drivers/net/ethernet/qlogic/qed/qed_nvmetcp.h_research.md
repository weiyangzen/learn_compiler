# Research: sources/linux/drivers/net/ethernet/qlogic/qed/qed_nvmetcp.h

## Purpose
`qed_nvmetcp.h` defines internal NVMe/TCP offload state for the QED driver. It provides TCP timer constants, per-function state, per-connection state, hash wrapper types, and build-gated allocation/setup/free declarations.

## Important APIs/Data Structures
- `QED_NVMETCP_FW_CQ_SIZE` sets firmware CQ entries to 4096.
- `QED_TCP_FLOW_LABEL`, `QED_TCP_TWO_MSL_TIMER`, `QED_TCP_HALF_WAY_CLOSE_TIMEOUT`, `QED_TCP_MAX_FIN_RT`, and `QED_TCP_SWS_TIMER` provide default TCP offload parameters.
- `struct qed_nvmetcp_info` stores the connection resource lock, reusable connection free list, task capacity, event context, and async event callback.
- `struct qed_hash_nvmetcp_con` wraps a connection pointer in an hlist node for `cdev->connections`.
- `struct qed_nvmetcp_conn` carries connection identity, queue chains, DMA addresses, MAC/IP/TCP parameters, update flags, firmware queue IDs, and NVMeTCP CCCID/ITID table metadata.

## Control Flow
The header has no executable control flow beyond `CONFIG_QED_NVMETCP` stubs. When enabled, allocation/setup/free are implemented in `qed_nvmetcp.c`; when disabled, allocation returns `-EINVAL` and setup/free become no-ops.

## Dependencies
The header depends on Linux list, slab, spinlock, QED chain APIs, TCP common definitions, public NVMeTCP interface structures, QED core types, HSI firmware structures, MCP, and SPQ definitions.

## Integration Points
`qed_hwfn->p_nvmetcp_info` points at `struct qed_nvmetcp_info`. `struct qed_nvmetcp_conn` is the shared object used by public NVMeTCP ops, connection hash management, queue chain allocation, and firmware ramrod construction. The `CONFIG_QED_NVMETCP` guard lets core code reference the feature while preserving builds that omit NVMeTCP.

## Risks
The connection structure mirrors firmware expectations and public interface inputs; mismatched field widths or endian handling in users of this header can break offload setup. The free-list and callback fields require correct lifetime management because the header exposes raw pointers rather than reference-counted objects.

## Test/Build Signals
Compile with and without `CONFIG_QED_NVMETCP` to validate both real declarations and stubs. Runtime validation is indirect through `qed_nvmetcp.c`: allocation should initialize the info object, setup should initialize the lock, and free should reclaim all cached connections.

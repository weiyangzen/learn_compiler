# Research: sources/linux/drivers/net/ethernet/broadcom/cnic_if.h

## Purpose

`cnic_if.h` defines the public in-kernel interface between the Broadcom/QLogic CNIC core, lower Ethernet drivers, and upper-layer protocol users such as iSCSI, FCoE, RDMA, and L4 connection-management code. It provides module identity constants, generic KWQE/KCQE queue records, control-message formats, exported device/socket abstractions, callback tables, and registration functions.

## Important APIs/Data Structures

- `CNIC_MODULE_VERSION` and `CNIC_MODULE_RELDATE` identify this interface version as `2.5.22` from `July 20, 2015`.
- `CNIC_ULP_RDMA`, `CNIC_ULP_ISCSI`, `CNIC_ULP_FCOE`, and `CNIC_ULP_L4` enumerate upper-layer protocol slots. `MAX_CNIC_ULP_TYPE` bounds the public ULP array size.
- `CNIC_PAGE_BITS`, `CNIC_PAGE_SIZE`, `CNIC_PAGE_ALIGN`, and `CNIC_PAGE_MASK` cap CNIC ring page sizing at native page size up to 16 KiB.
- `struct kwqe`, `struct kwqe_16`, and `struct kcqe` are generic work/completion queue records. Their opcode and layer masks classify entries before protocol-specific interpretation.
- `struct cnic_ctl_info` and `struct drv_ctl_info` are bidirectional control envelopes. CNIC-to-driver commands include start, stop, completion, and stats requests; driver-to-CNIC commands include IO/context writes, SPQ credit returns, L2 start/stop, iSCSI stopped notification, and ULP register/unregister notifications.
- `struct cnic_fc_npiv_tbl` stores NPIV WWPN/WWNN entries for FCoE, with up to 64 entries.
- `struct cnic_ops` is the callback table a lower driver receives when registering CNIC support. It contains CNIC event and control handlers protected by RCU during unregister.
- `struct cnic_irq` and `struct cnic_eth_dev` describe lower-driver hardware resources exposed to CNIC: PCI device, MMIO windows, context-table sizing, connection limits, FCoE identity values, iSCSI L2 client information, IRQ vectors, and driver callback methods.
- `struct cnic_sockaddr` and `struct cnic_sock` model offloaded connection addressing and state, including IPv4/IPv6 addresses, ports, VLAN, MAC addresses, MTU, CIDs, TCP options, keepalive settings, flags, reference count, state, and up to three pending KWQEs.
- `struct cnic_dev` is the CNIC-facing device object. It exposes registration, queue-submission, connection-management, netlink, and NPIV methods, plus netdev/PCI/MMIO references and capacity fields.
- `CNIC_WR`, `CNIC_WR16`, `CNIC_WR8`, `CNIC_RD`, and `CNIC_RD16` are small MMIO accessor macros using `dev->regview`.
- `struct cnic_ulp_ops` is the callback table upper-layer protocols register with CNIC. It covers lifecycle, KCQE delivery, network events, connection completion/close/abort notifications, iSCSI netlink send, and stats collection.
- `cnic_register_driver()` and `cnic_unregister_driver()` are the exported ULP registration entry points.

## Control Flow

The header defines callback-driven control flow rather than direct implementation:

1. An upper-layer protocol calls `cnic_register_driver(ulp_type, ulp_ops)` to make its `struct cnic_ulp_ops` callbacks available to CNIC.
2. A lower Ethernet driver exposes a `struct cnic_eth_dev` with device resources and driver operations such as `drv_register_cnic`, `drv_submit_kwqes_32`, `drv_submit_kwqes_16`, and `drv_ctl`.
3. CNIC creates or activates a `struct cnic_dev`, registers with the lower driver using `struct cnic_ops`, and uses lower-driver callbacks to submit KWQEs or issue control operations.
4. Firmware completions arrive as generic `struct kcqe` entries. CNIC decodes layer/opcode bits and forwards relevant completions to ULPs through `indicate_kcqes` or connection-manager callbacks.
5. ULP connection operations flow through `struct cnic_dev` methods such as `cm_create`, `cm_connect`, `cm_abort`, `cm_close`, and `cm_destroy`, with per-connection state stored in `struct cnic_sock`.
6. Shutdown reverses registration through ULP unregister and lower-driver unregister paths, with RCU protection around callback use.

## Dependencies

- Includes `bnx2x/bnx2x_mfw_req.h` for management firmware request types such as `union drv_info_to_mcp` and FCoE capability data.
- Relies on common Linux kernel types and APIs: `struct module`, `struct pci_dev`, `struct net_device`, `dma_addr_t`, `atomic_t`, `struct list_head`, `ETH_ALEN`, `struct sockaddr_in`, `struct sockaddr_in6`, `PAGE_SHIFT`, `ALIGN`, and MMIO accessors such as `readl`/`writel`.
- Depends on protocol definitions for iSCSI/FCoE/RDMA/L4 only through shared constants, callback slots, and opaque ULP contexts; protocol-specific wire layouts are defined elsewhere, notably `cnic_defs.h`.
- Uses RCU discipline as documented in comments for CNIC and ULP callback tables.

## Integration Points

- Lower Broadcom Ethernet drivers integrate by filling `struct cnic_eth_dev` and supporting registration, unregister, KWQE submission, control commands, and optional NPIV table access.
- CNIC core integrates upward through `cnic_register_driver()` and `cnic_unregister_driver()`, then invokes `struct cnic_ulp_ops` callbacks for lifecycle, completions, network events, and connection state changes.
- Firmware queues integrate through the generic `kwqe`, `kwqe_16`, and `kcqe` records; detailed command overlays come from CNIC firmware-definition headers.
- The connection-management interface in `struct cnic_dev` bridges ULP socket-like requests to hardware offload CIDs and KWQE command sequences.
- MMIO macros provide local register access for code that owns a `struct cnic_dev` and valid `regview` mapping.

## Risks

- This is an ABI-style kernel interface. Reordering fields or changing callback signatures can break lower drivers, ULP drivers, or out-of-tree consumers.
- Callback lifetime is guarded by RCU according to comments; incorrect unregister ordering can leave stale function pointers or module references.
- `struct cnic_sock` contains several bit flags and embedded KWQE records. Mismanaging state bits can duplicate offload scheduling, miss close/error transitions, or leak references.
- Page-size capping to 16 KiB is deliberate for ring sizing. Changing it without matching hardware assumptions can break queue layout.
- MMIO macros assume a valid `regview` pointer and correct register offsets; no local bounds checking is possible in the macro layer.

## Test/Build Signals

- A successful kernel build with CNIC-enabled Broadcom drivers and ULP users validates header visibility, included type availability, and callback signatures.
- Registration/unregistration tests should exercise RCU-protected callback paths and module reference lifetimes.
- Runtime signals include successful lower-driver CNIC registration, KWQE submission, KCQE delivery, connection create/connect/close/abort cycles, iSCSI/FCoE stats commands, and clean unload/reload behavior.
- Static analysis can check that control command unions are interpreted only according to the matching `cmd`, and that `cnic_sock` reference counts and flags are updated consistently.

# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb4/cxgb4_uld.c

## Purpose
This file implements the cxgb4 Upper Layer Driver registration and SGE resource management layer. It lets RDMA, iSCSI, crypto, IPsec, TLS, and related ULDs register callbacks, receive adapter attach/detach notifications, and use offload RX/TX queues.

## Important APIs/Data Structures
- `cxgb4_register_uld()` and `cxgb4_unregister_uld()` manage global ULD registration and are exported.
- `cxgb4_uld_enable()` adds an adapter to the global adapter list and allocates resources for already registered ULDs.
- `t4_uld_mem_alloc()` and `t4_uld_mem_free()` allocate adapter arrays for ULD state and SGE ULD queue info.
- `t4_uld_clean_up()` shuts down all active ULDs on an adapter.
- `uldrx_handler()` dispatches CPL/offload ingress messages to ULD RX or LRO handlers and updates queue stats.
- Queue helpers configure, allocate, enable/quiesce, IRQ-bind, and free ULD RX/TX queues.
- `uld_init()` fills `struct cxgb4_lld_info` for an attaching ULD.
- Optional `cxgb4_set_ktls_feature()` coordinates firmware kTLS enablement with ULD connection restrictions.

## Control Flow
When an adapter becomes ULD-capable, `cxgb4_uld_enable()` links it into `adapter_list` under `uld_mutex` and calls `cxgb4_uld_alloc_resources()` for each registered ULD. Resource allocation checks adapter capability and chip restrictions, configures queue metadata, allocates SGE RX queues, requests MSI-X IRQs, enables RX if the adapter is fully initialized, allocates shared or type-specific TX queues, copies callback info, and calls the ULD `add()` callback with populated low-level information.

When a ULD unregisters or an adapter cleans up, shutdown clears callbacks/handle, releases TX queues, quiesces RX, frees IRQs, frees SGE queues, and releases queue metadata. RX handling unwraps firmware-wrapped CPL messages before dispatching to the registered handler.

## Dependencies
The file depends on kernel list, IRQ, PCI, skb, debugfs/export APIs and driver headers `cxgb4.h`, `cxgb4_uld.h`, `t4_regs.h`, `t4fw_api.h`, and `t4_msg.h`.

## Integration Points
It sits between the base Ethernet driver and ULD modules. It touches adapter global lists, SGE queue allocation, MSI-X affinity, firmware params, netevent notifier registration, offload send queues, TID/L2T resources, and state-change callbacks.

## Risks
Global `uld_mutex` protects registration, but resource allocation spans many subsystems with complex rollback. Shared offload TX queues use reference counts and must not be freed while another ULD still uses them. kTLS enablement rejects active ULD connections; incorrect connection accounting can block or permit unsafe mode changes. RX handler behavior depends on valid callback pointers after attach.

## Test/Build Signals
Signals include exported symbol resolution for ULD modules, attach/detach cycles for each ULD type, IRQ allocation rollback tests, LRO and non-LRO RX dispatch, adapter shutdown without leaked queues, and kTLS enable/disable behavior with active and inactive ULD connections.

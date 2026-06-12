# Research: sources/linux/drivers/infiniband/hw/hfi1/netdev_rx.c

## Purpose
`netdev_rx.c` manages HFI1 receive resources for accelerated netdev/IPoIB traffic. It allocates receive contexts, attaches NAPI and MSI-X interrupts, enables/disables hardware receive queues, maintains lifecycle reference counts, and stores per-netdevice lookup data in an xarray.

## Important APIs and Data Structures
- `hfi1_alloc_rx()` allocates `struct hfi1_netdev_rx`, a dummy netdevice for NAPI ownership, initializes the xarray, and stores it in `dd->netdev_rx`.
- `hfi1_netdev_rx_init()` increments the netdev user count and creates RX queues on first use.
- `hfi1_netdev_rx_destroy()` decrements the user count and destroys RX queues when the last user exits.
- `hfi1_netdev_enable_queues()` and `hfi1_netdev_disable_queues()` gate NAPI and hardware receive context enablement by an atomic enabled count.
- `hfi1_num_netdev_contexts()` computes how many contexts to allocate from AIP capability, available contexts, CPUs on the device node, and `HFI1_MAX_NETDEV_CTXTS`.
- `hfi1_netdev_add_data()`, `hfi1_netdev_remove_data()`, `hfi1_netdev_get_data()`, and `hfi1_netdev_get_first_data()` manage the QPN/ID lookup table.

## Control Flow
- Context allocation creates `hfi1_ctxtdata`, sets netdev receive capabilities and handlers, creates receive header/eager buffers, programs receive control defaults, and requests a netdev MSI-X interrupt.
- RX queue initialization allocates one `hfi1_netdev_rxq` per configured netdev context, assigns receive contexts, binds each context to a NAPI object, disables busy poll, adds NAPI to the dummy netdevice, and requests netdev receive IRQs.
- Queue enable iterates all RX queues, enables NAPI, and enables receive context plus interrupt-available bits in hardware.
- Queue disable synchronizes netdev IRQs first, disables receive context and interrupt availability, synchronizes NAPI, and then disables NAPI.
- RX destruction removes NAPI, frees IRQ/context resources, drops context references, and frees the queue array.
- Top-level free releases the dummy netdevice and RX support allocation.

## Dependencies
- Includes `sdma.h`, `verbs.h`, `netdev.h`, `hfi.h`, Linux netdevice/etherdevice headers, and RDMA verbs.
- Calls HFI1 context, receive queue, eager buffer, receive-control, P_Key, TID, and stats helpers.
- Uses `msix_netdev_request_rcd_irq()`, `msix_free_irq()`, and `msix_netdev_synchronize_irq()`.
- Uses Linux NAPI and xarray APIs.

## Integration Points
- `ipoib_rx.c` invokes init/destroy for accelerated IPoIB netdevices.
- `ipoib_main.c` invokes enable/disable on netdevice open/stop and uses the xarray data table.
- `msix.c` depends on `hfi1_netdev_ctxt_count()` and `hfi1_netdev_get_ctxt()` from the companion header during netdev IRQ synchronization.
- Hardware receive handlers referenced here deliver packets into netdev NAPI polling.

## Risks
- `hfi1_netdev_rx_init()` increments `netdevs` before queue initialization; if first initialization fails, the counter state can remain advanced unless higher-level cleanup compensates.
- `hfi1_netdev_disable_queues()` uses `atomic_dec_if_positive()` to decide whether this is the last enabled user; pairing bugs can leave queues enabled or disable them too early.
- Error unwinding in RX queue initialization loops from the current index down to zero and must tolerate partially initialized entries.
- Netdev contexts are marked no busy-poll; enabling unsupported busy-poll elsewhere would conflict with this design.
- The xarray functions use `GFP_NOWAIT`, so insertion can fail under memory pressure and callers must handle that failure.

## Test and Build Signals
- Build signals include receive-context helper API compatibility, NAPI function signatures, xarray APIs, and MSI-X netdev helper declarations.
- Runtime tests should create and destroy multiple accelerated IPoIB devices, open and close them in different orders, exercise IRQ synchronization during close, and verify ID table lookup/removal.
- Fault cases should cover no AIP capability, no available contexts, context allocation failure, eager buffer setup failure, and MSI-X request failure.

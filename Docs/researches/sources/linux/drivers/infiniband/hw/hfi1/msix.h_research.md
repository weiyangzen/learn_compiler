# Research: sources/linux/drivers/infiniband/hw/hfi1/msix.h

## Purpose
`msix.h` declares the HFI1 MSI-X management interface. It exposes initialization, request, cleanup, per-vector free, and netdev-specific interrupt helpers implemented by `msix.c`.

## Important APIs and Data Structures
- `msix_initialize()` prepares PCI MSI-X vectors and HFI1 metadata.
- `msix_request_irqs()` requests the standard HFI1 interrupt set.
- `msix_clean_up_interrupts()` releases all MSI-X resources.
- `msix_request_general_irq()`, `msix_request_rcd_irq()`, and `msix_request_sdma_irq()` request individual interrupt classes.
- `msix_free_irq()` releases one vector by MSI-X index.
- `msix_netdev_request_rcd_irq()` and `msix_netdev_synchronize_irq()` are the netdev receive-context hooks.

## Control Flow
- This header does not implement logic. It defines the callable phases used by HFI1 initialization, context setup, netdev setup, and teardown.

## Dependencies
- Includes `hfi.h` for `struct hfi1_devdata`, `struct hfi1_ctxtdata`, and `struct sdma_engine` declarations.
- Function declarations depend on the concrete implementations in `msix.c`.

## Integration Points
- Device initialization code uses the generic MSI-X lifecycle declarations.
- SDMA setup, receive context setup, and netdev RX setup include this interface to request their vectors.
- Netdev queue disable paths use the synchronization declaration to drain IRQ handlers before disabling NAPI queues.

## Risks
- Callers must respect initialization order: request functions require successful `msix_initialize()`.
- `msix_free_irq()` takes an MSI-X vector index, not a Linux IRQ number; confusing the two would free the wrong resource or no resource.
- Netdev-specific declarations assume `dd->netdev_rx` and its receive contexts exist.

## Test and Build Signals
- Build signals are missing prototypes or type mismatches between callers and `msix.c`.
- Runtime validation belongs to the implementation: vector allocation, request/free ordering, and netdev IRQ synchronization.

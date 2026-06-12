# Research: sources/linux/drivers/net/ethernet/meta/fbnic/fbnic_irq.c

## Purpose
`fbnic_irq.c` manages fbnic MSI-X vectors and interrupt handlers. It covers firmware mailbox interrupts, MAC/PCS link interrupts, generic IRQ request/free helpers, MSI-X self-test, NAPI vector IRQ naming/request/free, and PCI MSI-X vector allocation/freeing.

## Important APIs/Data Structures
- `fbnic_fw_request_mbx()` requests the firmware mailbox threaded IRQ and brings the mailbox to ready state.
- `fbnic_fw_free_mbx()` disables, flushes, cleans, and frees the firmware mailbox vector.
- `fbnic_mac_request_irq()` and `fbnic_mac_free_irq()` manage the PCS/MAC link IRQ.
- `fbnic_request_irq()`, `fbnic_free_irq()`, and `fbnic_synchronize_irq()` wrap PCI vector lookup and IRQ operations.
- `struct fbnic_msix_test_data` tracks requested test IRQ vectors and interrupt status bitmap.
- `fbnic_msix_test()` validates mask, unmask, set, clear, and interrupt delivery behavior for NAPI-capable MSI-X vectors.
- `fbnic_napi_name_irqs()`, `fbnic_napi_request_irq()`, and `fbnic_napi_free_irq()` manage shared NAPI vector IRQ names and user counts.
- `fbnic_alloc_irqs()` and `fbnic_free_irqs()` allocate/free PCI MSI-X vectors.

## Control Flow
Firmware mailbox setup requests a disabled threaded IRQ, initializes the mailbox, polls firmware to ready state, enables the IRQ, and unmasks the firmware vector. The firmware interrupt polls mailbox Tx/Rx work and unmasks the vector. MAC IRQ setup requests the PCS vector and maps hardware causes to it; the handler checks link events and notifies phylink on link-down. MSI-X self-test temporarily requests NAPI vectors, manipulates interrupt mask/status registers, validates expected delivery or suppression, clears state, and frees all test IRQs. NAPI IRQ requests use a reference count so multiple vectors sharing a named IRQ only request/free at the first/last user.

## Dependencies
- Linux PCI IRQ vector, request_irq/request_threaded_irq, synchronization, and IRQ flag APIs.
- `fbnic.h`, `fbnic_netdev.h`, and `fbnic_txrx.h` for device/netdev/NAPI structures and ring-clean interrupt handler.
- Firmware mailbox APIs from `fbnic_fw.c`.
- CSR interrupt and MSI-X control register definitions from `fbnic_csr.h`.
- MAC operations and phylink integration for link event handling.

## Integration Points
- PCI probe allocates vectors with `fbnic_alloc_irqs()` before mailbox/MAC/NAPI setup.
- Firmware transport depends on the mailbox IRQ for asynchronous TLV processing after initial polling.
- Netdevice open/close paths request/free NAPI and MAC IRQs.
- Ettool offline self-test calls `fbnic_msix_test()`.
- Channel/ring reconfiguration synchronizes NAPI IRQs before swapping queue resources.

## Risks
- Firmware mailbox teardown must flush Tx completions and clean DMA rings after masking/synchronizing interrupts to avoid dangling DMA or waiters.
- MSI-X self-test manipulates real interrupt registers and requests vectors; it must not run concurrently with normal NAPI usage.
- NAPI IRQ user counts must remain balanced or IRQs can leak or be freed while still in use.
- MAC handler only calls `phylink_pcs_change()` on link-down in the shown path; link-up handling may depend on surrounding phylink polling/configuration.

## Test/Build Signals
- Build signals require IRQ handlers, PCI vector APIs, CSR macros, self-test enum definitions, and Tx/Rx interrupt handler declarations.
- Runtime signals include successful MSI-X allocation, firmware mailbox ready interrupt operation, MAC link interrupt handling, ethtool MSI-X self-test success, and balanced IRQ request/free logs.
- Stress validation should cover open/close cycles, device reset, mailbox timeout, offline self-test, channel reconfiguration, and CPU-count-dependent vector allocation.

# Research: sources/linux/drivers/net/wireless/quantenna/qtnfmac/pcie/pcie_priv.h

## Purpose
This header defines the common private PCIe bus state and helper API shared by generic PCIe probing and the Pearl/Topaz chip-specific transport implementations.

## Important APIs/Data Structures
`struct qtnf_pcie_bus_priv` contains the PCI device, chip callback table (`probe_cb`, `remove_cb`, suspend/resume, DMA mask), TX locks, reclaim tasklet, workqueue, mapped BAR pointers, shared-memory IPC endpoints, descriptor counts and ring indexes, TX/RX skb arrays, firmware block size, diagnostic counters, MSI state, TX stopped state, and flashboot flag. It declares common functions for control TX, skb array allocation, firmware-boot completion, shared-memory IPC initialization, and chip allocators. `qtnf_non_posted_write` performs a write followed by a read flush.

## Control Flow
The header itself has only the inline posted-write flush helper. The intended flow is: generic PCIe probe allocates a bus using a chip allocator; initializes the embedded `qtnf_pcie_bus_priv`; invokes the chip `probe_cb`; chip code configures descriptors, interrupts, NAPI, tasklets, and shared-memory IPC; firmware work eventually calls the common boot-done function.

## Dependencies
It includes PCI, spinlock, I/O, skb, workqueue, and interrupt kernel headers, plus local `shm_ipc.h` and `bus.h`. The helper assumes MMIO semantics for `writel`/`readl`.

## Integration Points
`pcie.c` owns common initialization and removal. `pearl_pcie.c` and `topaz_pcie.c` embed this as their first state member and use `get_bus_priv` to cast bus-private memory. `commands.c` reaches PCIe indirectly through `bus_ops->control_tx`, implemented by `qtnf_pcie_control_tx`.

## Risks
The embedded-struct pattern requires `struct qtnf_pcie_bus_priv base` to be first in chip-specific state so common casts remain valid. Ring indexes are shared across IRQ, NAPI, tasklet, and TX contexts, so lock discipline is critical. The skb array allocation packs TX and RX pointer arrays into one allocation, making descriptor counts part of memory layout.

## Test/Build Signals
Compile both Pearl and Topaz implementations after any change here. Runtime diagnostics should verify TX/RX descriptor counts, ring indexes, IPC counters, MSI state, and reclaim counters through debugfs. MMIO writes that require ordering should use `qtnf_non_posted_write` where hardware expects flushed side effects.

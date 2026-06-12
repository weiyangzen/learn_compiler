# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/pci.h

## Purpose
`pci.h` defines the PCI transport contract, queue IDs, descriptor counts, PCI device IDs, DMA descriptor layouts, PCI private state, MMIO accessors, and public PCI lifecycle prototypes.

## Important APIs/Data Structures
- Queue constants map BK/BE/VI/VO, beacon, TX command, management, high, HCCA, and H2C queues.
- `RTL_PCI_DEVICE()` helps chip-specific PCI ID tables attach a Realtek HAL config.
- PCI IDs cover multiple rtlwifi devices including RTL8188EE, RTL8723BE, RTL8192EE, RTL8821AE, RTL8812AE, and RTL8822BE.
- Descriptor structs include `rtl_tx_desc`, `rtl_rx_desc`, `rtl_tx_buffer_desc`, `rtl_rx_buffer_desc`, and `rtl_tx_cmd_desc`.
- `struct rtl8192_tx_ring` and `struct rtl8192_rx_ring` hold descriptor DMA memory, indices, skb queues/buffers, and new-flow read/write pointers.
- `struct rtl_pci` stores the PCI device, IRQ state, TX/RX rings, interrupt masks, ASPM constants, QoS state, retry limits, MSI state, and init flags.
- `struct rtl_pci_priv` embeds BT coexistence, LED control, `struct rtl_pci`, and bridge metadata.

## Control Flow
The header has no runtime flow, but its inline MMIO functions define how PCI read/write callbacks in `pci.c` access mapped device memory. `calc_fifo_space()` computes available circular FIFO space for read/write pointers.

## Dependencies
It depends on `<linux/pci.h>` and shared rtlwifi definitions from headers included by users, including hardware type values, `BUFDESC_SEG_NUM`, `enum acm_method`, and `struct rtl_priv`.

## Integration Points
- `pci.c` is the main consumer and implementation provider.
- Chip-specific modules use `RTL_PCI_DEVICE()` and call the declared probe/disconnect/PM functions.
- `core.c` and other shared code sometimes access PCI-specific structures through `rtl_pcipriv()` and `rtl_pcidev()` macros.

## Risks
- Queue ID constants must match hardware descriptor programming and `_rtl_mac_to_hwqueue()` behavior.
- Descriptor struct sizes and packing are hardware ABI; changing layout breaks DMA.
- `rtl_pcipriv()` assumes `rtlpriv->priv` is laid out as `struct rtl_pci_priv`, which is only valid for PCI devices.
- Several old and new TRX flow fields coexist; users must select fields based on `use_new_trx_flow`.

## Test/Build Signals
- Compile-time validation comes from descriptor and private-structure use in `pci.c` and chip-specific PCI registration.
- Runtime validation includes correctly allocated rings, queue polling, interrupt completion, and no descriptor ownership errors.

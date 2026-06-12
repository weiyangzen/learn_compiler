# Research: sources/linux/drivers/net/wireless/intersil/p54/p54pci.c

## Purpose
This file implements the PCI front end for Prism54 p54 devices. It probes PCI IDs, maps device registers, uploads LM86 firmware, manages DMA rings, handles interrupts/tasklets, transmits and receives frames, reads EEPROM through the common path, and registers the shared p54 mac80211 device.

## Important APIs/data structures
The module registers `p54p_driver` via `module_pci_driver()`. Important functions include `p54p_probe()`, `p54p_remove()`, `p54p_open()`, `p54p_stop()`, `p54p_upload_firmware()`, `p54p_tx()`, `p54p_interrupt()`, `p54p_tasklet()`, `p54p_refill_rx_ring()`, `p54p_check_rx_ring()`, and `p54p_check_tx_ring()`. It uses `struct p54p_priv`, `struct p54p_csr`, `struct p54p_ring_control`, and `struct p54p_desc` from `p54pci.h`.

## Control flow
Probe enables the PCI device, claims BAR resources, configures 32-bit DMA, allocates common p54 state, maps registers, allocates a coherent ring-control block, installs bus hooks, and requests firmware asynchronously. The firmware callback opens the device, uploads firmware, reads EEPROM, stops the device, registers common mac80211 state, and completes probe setup or releases the driver on failure.

Open requests IRQ, resets and uploads firmware through direct memory windows, initializes RX rings, writes the ring-control DMA base, enables init interrupt, resets the device, waits for boot completion, then enables update interrupts. Interrupts acknowledge device status and either complete boot or schedule a tasklet. The tasklet reclaims TX rings, processes RX rings through `p54_rx()`, refills RX descriptors, and notifies firmware with an update interrupt. Stop disables interrupts, frees IRQ/tasklet, resets the device, unmaps all ring DMA buffers, frees SKBs, and clears the ring-control block.

## Dependencies
The file depends on PCI core APIs, DMA mapping/coherent allocation, firmware loader, tasklets, IRQs, completions, p54 common APIs, firmware parsing, EEPROM reading, and LMAC frame helpers.

## Integration points
It provides the `open`, `stop`, and `tx` callbacks consumed by `main.c`. It calls `p54_parse_firmware()`, `p54_read_eeprom()`, `p54_register_common()`, `p54_unregister_common()`, `p54_rx()`, and `p54_free_skb()`.

## Risks
DMA ring ownership is sensitive: descriptor indexes, memory barriers, sync/unmap calls, and SKB ownership must match firmware behavior. Firmware callback failure calls `device_release_driver()`, so remove paths must tolerate partially initialized state. The firmware variant must be LM86 for PCI. IRQ/tasklet teardown must happen before ring buffers are freed.

## Test/build signals
Build signals require `CONFIG_P54_PCI` and PCI support, producing `p54pci`. Runtime signals include firmware `isl3886pci` loading, boot completion, EEPROM parse success, device registration, RX/TX DMA mapping logs only on failure, and suspend/resume callbacks under PM sleep.

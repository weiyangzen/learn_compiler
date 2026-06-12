# Research: sources/linux/drivers/net/wwan/iosm/iosm_ipc_pcie.h

## Purpose
This header defines the IOSM PCIe device state, supported device IDs, BAR/doorbell constants, MSI vector count, sleep mode enum, SKB DMA control block, and PCIe helper API.

## Important APIs/Data Structures
`struct iosm_pcie` stores PCI device, generic device, mapped IPC registers, scratchpad mapping, IMEM pointer, BAR numbers, MSI vector count, doorbell offsets, suspend flag, and D3L2 support mode. `struct ipc_skb_cb` stores DMA mapping metadata in `skb->cb`, and `enum ipc_ul_usr_op` tags SKB ownership/completion behavior.

## Control Flow
PCIe probe initializes this state, lower layers use it to fire doorbells, allocate/free DMA-backed SKBs, and test link/ASPM status. PM callbacks use the exported suspend/resume helpers.

## Dependencies
It includes Linux device, PCI, SKB headers and the IOSM IRQ header. It forward-interacts with IMEM through the `imem` pointer.

## Integration Points
Used by almost all listed modules: IMEM owns `pcie`, IRQ computes doorbells from it, MUX/IMEM ops allocate SKBs from it, and PM/protocol use it to notify CP.

## Risks
`skb->cb` size assumptions are enforced in code, but all users must respect `IPC_CB` metadata. Doorbell BAR constants and device IDs are hardware-specific.

## Test/Build Signals
Build signals include consistent `IPC_CB` usage. Runtime signals are successful DMA operations, recognized Intel 7360/7560 devices, active data link checks, and valid suspend/resume behavior.

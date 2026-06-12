# Research: sources/linux/drivers/ntb/msi.c

## Purpose
This file provides a generic NTB MSI helper library. It lets an NTB endpoint reserve memory windows for MSI writes, allocate local MSI IRQs, export compact descriptors to a peer, and trigger a peer interrupt by writing MSI data into the peer's mapped MSI window.

## Important APIs/data structures
`struct ntb_msi` is stored on `ntb->msi` and records the local MSI base/end address, a descriptor-change callback, and an array of ioremapped peer memory windows. Public APIs include `ntb_msi_init()`, `ntb_msi_setup_mws()`, `ntb_msi_clear_mws()`, `ntbm_msi_request_threaded_irq()`, and `ntb_msi_peer_trigger()`. `struct ntb_msi_desc` is filled with `addr_offset` and `data` so another host can recreate the MSI write.

`struct ntb_msi_devres` links a requested MSI descriptor to devres cleanup and to the `write_msi_msg` callback that refreshes descriptor data when the MSI core retargets an interrupt.

## Control flow
`ntb_msi_init()` checks peer count, allocates `ntb->msi`, and maps the last peer memory windows, reserving one outbound MW per peer. After link-up, `ntb_msi_setup_mws()` reads the first associated PCI MSI descriptor, aligns the MSI address for every peer's highest inbound memory window, programs those inbound windows, and records the usable MSI address interval.

IRQ allocation scans associated MSI descriptors. `ntbm_msi_request_threaded_irq()` skips descriptors already carrying actions, requests one with devres, validates that its MSI address lies inside the programmed memory window, installs a descriptor-change callback, and returns the IRQ number. `ntb_msi_peer_trigger()` converts a peer descriptor's address offset into a u32 index in the mapped peer window and writes the MSI data value.

## Dependencies
The file depends on the NTB core memory-window APIs, Linux MSI descriptor APIs, PCI device MSI state, devres-managed IRQs and ioremaps, and low-level MMIO writes. It requires NTB devices that expose enough memory windows and PCI MSI descriptors associated with `ntb->pdev->dev`.

## Integration points
NTB transport and `ntb_msi_test` call into this library to exchange interrupt descriptors through scratchpads or doorbells. NTB hardware drivers only need to implement the standard memory-window and peer-window operations; the MSI helper builds on those generic callbacks.

## Risks
MSI setup assumes the last/highest memory windows can be reserved for MSI use, which reduces windows available to other clients. `ntb_msi_setup_mws()` computes a shared address interval across peers; incorrect alignment or size reporting from hardware drivers can make descriptors invalid. The error path clears previously programmed windows but uses a peer-window lookup inside the cleanup loop, so cleanup correctness depends on peer index handling. Triggering does not validate `peer` bounds or descriptor offset beyond the mapped window, so callers must pass trusted descriptors.

## Test/build signals
The file is built when `CONFIG_NTB_MSI` is enabled. Successful runtime signs include `ntb_msi_init()` returning zero, MSI windows programming after link-up, and `ntbm_msi_request_threaded_irq()` returning valid IRQs. The primary functional signal is `ntb_msi_test`: peer descriptors appear through debugfs and triggering them increments local occurrence counters.

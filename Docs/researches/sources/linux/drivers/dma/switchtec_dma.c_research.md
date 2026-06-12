# Research: sources/linux/drivers/dma/switchtec_dma.c

## Purpose
This file implements a PCI DMAengine driver for Microchip Switchtec switch DMA hardware. It presents the engine as a `DMA_MEMCPY` provider backed by per-channel submission and completion rings in coherent memory. The driver’s main job is to manage those rings, translate DMAengine memcpy requests into hardware submission entries, process completion entries, and coordinate channel reset, pause, halt, and teardown across PCIe MMIO and MSI-X interrupts.

## Important APIs and Data Structures
`struct switchtec_dma_dev` is the device-wide container. It owns the DMAengine `dma_device`, the mapped BAR, an RCU-protected `pdev` pointer used to guard surprise-removal-sensitive MMIO access, the array of channel objects, the discovered channel count, and the shared channel-status interrupt vector.

`struct switchtec_dma_chan` is the per-channel execution context. It embeds a `dma_chan`, stores separate MMIO views for hardware control registers and firmware/configuration registers, and uses three locks for different domains: `hw_ctrl_lock` for pause/halt/reset control, `submit_lock` for descriptor production, and `complete_lock` for completion consumption. It also owns the submission queue (`hw_sq`), completion queue (`hw_cq`), software descriptor ring (`desc_ring[]`), head/tail indices, completion queue tail, phase tag, and a tasklet for deferred completion cleanup.

`struct switchtec_dma_desc` is a fixed slot in the software ring. It holds the `dma_async_tx_descriptor`, points at its paired hardware submission entry in `hw_sq`, caches the original transfer size for residue reporting, and tracks whether the hardware has completed the slot.

`struct switchtec_dma_hw_se_desc` and `struct switchtec_dma_hw_ce` model the hardware submission and completion entry formats. The submission entry includes opcode, control bits, byte count, source/destination addresses, fabric IDs, and CID. The completion entry returns byte-count progress, status code, CID, and phase-tag ownership.

Key DMAengine hooks are `switchtec_dma_prep_memcpy()`, `switchtec_dma_tx_submit()`, `switchtec_dma_issue_pending()`, `switchtec_dma_tx_status()`, `switchtec_dma_pause()`, `switchtec_dma_resume()`, `switchtec_dma_terminate_all()`, `switchtec_dma_synchronize()`, and resource allocation/free methods.

## Control Flow
Probe begins in `switchtec_dma_probe()`: enable the PCI function, set a 64-bit DMA mask, request BAR resources, enable bus mastering, and hand off to `switchtec_dma_create()`. Creation maps BAR0, allocates MSI-X vectors, requests the global channel-status IRQ, reads the hardware channel count, enumerates channels, wires up the DMAengine callback table, and registers the DMA device.

Channel enumeration in `switchtec_dma_chans_enumerate()` allocates an array of `switchtec_dma_chan *` and then calls `switchtec_dma_chan_init()` once per hardware channel. Initialization builds the MMIO pointers, sets up locks and the tasklet, performs `pause_reset_channel()` to put the hardware in a known state, programs performance-tuning fields, configures the SE threshold in `valid_en_se`, requests the per-channel completion IRQ from the vector found in firmware registers, and adds the channel to the DMAengine channel list.

DMAengine clients allocate channel resources through `switchtec_dma_alloc_chan_resources()`. That path allocates coherent submission and completion queues, allocates one software descriptor object per ring slot, writes SQ/CQ base addresses and sizes into firmware registers, enables the channel, resets it, unhalts it, and then marks both submission and completion rings active. `dma_cookie_init()` resets cookie sequencing at this point.

Request preparation is ring-slot based rather than alloc-per-transfer. `switchtec_dma_prep_desc()` acquires `submit_lock`, checks `ring_active`, verifies free ring space with `CIRC_SPACE()`, picks the descriptor at `head`, fills the hardware submission entry with addresses, byte count, CID, and control flags, and returns with the lock intentionally still held. `switchtec_dma_tx_submit()` is responsible for assigning the cookie, advancing `head` with `smp_store_release()`, and finally releasing the lock.

Submission to hardware occurs in `switchtec_dma_issue_pending()`, which writes the software head index into the hardware SQ tail register. The hardware naming is inverted relative to the kernel, so this is effectively the producer head update.

Completions arrive either through `switchtec_dma_isr()` plus tasklet scheduling or through polling via `switchtec_dma_tx_status()` when interrupts were suppressed by the client. `switchtec_dma_cleanup_completed()` is the core consumer: it walks completion entries in CQ order using the phase tag to detect ownership, maps CIDs back to software descriptors, computes residue from `orig_size - cpl_byte_cnt`, decodes error status into a `dmaengine_result`, advances the CQ head visible to hardware, and only retires descriptors in-order from the software tail even if completions arrived out of order.

Termination and synchronization are explicit state machines. `switchtec_dma_terminate_all()` disables completion processing and issues `pause_reset_channel()`. `switchtec_dma_synchronize()` force-aborts outstanding descriptors, re-enables and resets the hardware channel, unhalts it, reinitializes all ring indices and cookies, and reactivates completion processing so the channel can be reused cleanly.

## Dependencies
This file depends on Linux DMAengine, PCI core services, coherent DMA allocation, MSI-X IRQ management, tasklets, circular-buffer helpers, bitfield macros, and polling helpers. It includes `dmaengine.h` from the local driver directory rather than `virt-dma.h` because it manages cookies and callbacks directly instead of layering on virt-dma queues.

The implementation also depends on RCU to guard MMIO access after device removal: many helpers first test `rcu_dereference(swdma_dev->pdev)` and bail out with `-ENODEV` if teardown has detached the device.

## Integration Points
Integration is PCI-centric rather than OF-centric. The driver matches a large table of Microsemi/Microchip and Efar device IDs constrained by PCI class code, allocates MSI-X vectors directly from the PCI function, and registers a DMAengine memcpy provider on top.

Client integration is intentionally narrow: the device advertises `DMA_MEMCPY` and `DMA_PRIVATE`, not generic slave or cyclic capabilities. DMAengine users submit memcpy descriptors, optionally with `DMA_PREP_INTERRUPT` and `DMA_PREP_FENCE`, which become hardware `LIOF` and `BRR` control bits.

Internally, channel firmware registers provide integration with hardware queue addresses, queue sizes, interrupt vectors, and performance configuration. The driver also logs channel pause-status reasons through the shared status interrupt and the `channel_status_str[]` table.

## Risks
Ring management is concurrency-heavy. Correctness depends on the lock split, release/acquire barriers on head/tail/phase-tag updates, and careful ordering between software state and MMIO writes. Small maintenance errors here could cause descriptor reuse before completion or lost completions.

Out-of-order completions are supported, but only partially retired when the software tail reaches a completed descriptor. That is correct for ordered cookie completion, yet it means a stuck earlier descriptor can block reclamation of later finished work.

Several teardown paths assume the hardware will respond to halt, pause, and reset polling within bounded time. If the device wedges, the channel can remain unusable or partially reset.

Resource cleanup on some allocation failures is broad but not entirely symmetric. For example, `switchtec_dma_alloc_chan_resources()` does not explicitly unwind previously enabled hardware stages on every intermediate failure, so correctness depends on later channel-free paths or probe unwind.

The driver is also removal-sensitive. It mitigates this with RCU checks, but any future MMIO access added without those checks would risk use-after-remove behavior.

## Test and Build Signals
Build requirements are PCI, DMAengine, MSI-X, coherent DMA, tasklet, and polling infrastructure. The module registers through `module_pci_driver(switchtec_dma_pci_driver)` and identifies itself as `Switchtec PCIe Switch DMA Engine`.

Relevant runtime signals from the file are:
- successful PCI enable, BAR request, MSI-X vector allocation, and BAR mapping during probe
- nonzero channel count and successful per-channel IRQ registration
- successful coherent SQ/CQ allocation and queue-base programming in `switchtec_dma_alloc_desc()`
- `switchtec_dma_cleanup_completed()` draining CEs without phase-tag stalls or status-code errors
- `switchtec_dma_chan_status_isr()` staying quiet; any logged pause reason indicates hardware-detected faults

Debug output around performance config, IRQ vectors, channel counts, and CE dumps provides the main observability for bring-up and failure triage.

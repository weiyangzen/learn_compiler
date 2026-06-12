# Research: sources/linux/drivers/ntb/test/ntb_msi_test.c

## Purpose
This file implements an NTB client that tests the generic NTB MSI library by allocating local MSI interrupts, publishing their descriptors through scratchpads, discovering peer descriptors via doorbells, and exposing debugfs controls to trigger peer MSI interrupts.

## Important APIs/data structures
`struct ntb_msit_ctx` stores the NTB device, debugfs directory, setup work, local ISR contexts, and a flexible array of peer state. Each ISR context tracks IRQ index, IRQ number, occurrence count, and `struct ntb_msi_desc`. Each peer stores peer index, interrupt count, initialization completion, and copied descriptor array.

Important callbacks are `ntb_msit_link_event()`, `ntb_msit_db_event()`, `ntb_msit_desc_changed()`, and `ntb_msit_isr()`. Debugfs files expose local/peer port, peer interrupt count, readiness wait, trigger write, and per-IRQ occurrence counters.

## Control flow
Probe validates peer count, scratchpad safety, and scratchpad capacity for `2 * num_irqs + 1` entries. It initializes scratchpad 0 to -1, unmasks peer doorbells, initializes the MSI helper, allocates context, creates debugfs, registers NTB callbacks, and enables the link.

When the link comes up, setup work calls `ntb_msi_setup_mws()`, requests up to `num_irqs` local MSI IRQs, writes each descriptor's address offset and data into scratchpads, stores the number of valid IRQs in scratchpad 0, and rings a peer doorbell. Doorbell events read each notifying peer's count and descriptor scratchpads, replace the peer descriptor array, and complete the peer readiness object. Debugfs trigger writes call `ntb_msi_peer_trigger()`.

## Dependencies
The file depends on NTB core link, scratchpad, and doorbell APIs; the NTB MSI helper; debugfs; workqueues; completions; devm allocations; and PCI naming. It requires enough scratchpads and MSI-capable NTB hardware.

## Integration points
It registers as an `ntb_client` and uses `ntb_set_ctx()` to receive link and doorbell events. It validates the behavior of `drivers/ntb/msi.c` and NTB hardware drivers that implement memory-window translation needed for MSI writes.

## Risks
Scratchpad layout is fixed and scales linearly with `num_irqs`; excessive `num_irqs` makes probe fail. Peer descriptor arrays are replaced from atomic doorbell context with `GFP_ATOMIC`, so allocation failure silently skips update. Occurrence counters are simple integers and not synchronized for concurrent reads. Cleanup clears MSI windows and frees peer descriptor arrays but setup work must not race with removal.

## Test/build signals
The module builds under `CONFIG_NTB_MSI_TEST` with `CONFIG_NTB_MSI`. Runtime success is visible when peer debugfs `ready` completes, `count` reports discovered interrupts, writing an IRQ index to `peerN/trigger` succeeds, and the remote `irqX_occurrences` counter increments.

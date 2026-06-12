# Research: sources/linux/drivers/ntb/hw/mscc/ntb_hw_switchtec.c

## Purpose
This file implements the Microsemi/Microchip Switchtec NTB hardware driver. It binds to Switchtec management devices through a `class_interface`, exposes a Linux `struct ntb_dev`, and translates generic NTB operations into Switchtec partition-control, doorbell/message, scratchpad, and memory-window register programming. It supports a normal switch topology and a crosslink topology, with optional LUT-backed memory windows controlled by the `use_lut_mws` module parameter.

## Important APIs/data structures
The central state is `struct switchtec_ntb`, which embeds `struct ntb_dev` and stores the Switchtec device, self/peer partition IDs, MMIO register bases, shared memory-window state, doorbell masks/shifts, memory-window maps, link state, and link-status work item. `struct shared_mw` is the inter-host shared metadata page containing a magic value, link status, partition ID, advertised memory-window sizes, and 128 scratchpads.

The exported NTB behavior is collected in `switchtec_ntb_ops`: memory-window count/alignment/translation, peer memory-window address lookup, link enable/disable/status, doorbell read/mask/set/clear, peer doorbell address/set, and scratchpad read/write/address operations. Module parameters are `max_mw_size` and `use_lut_mws`.

## Control flow
Module init registers `switchtec_interface` with `switchtec_class`. `switchtec_ntb_add()` filters for bridge-class Switchtec devices, allocates `switchtec_ntb`, discovers self and peer partitions, maps NTB control/dbmsg regions, initializes memory-window maps, configures requester IDs, optionally initializes crosslink mode, sets up doorbells/messages, allocates the shared LUT window, registers doorbell/message IRQs, sends a force-down link message to the peer, and finally calls `ntb_register_device()`.

Memory-window setup locks the peer partition, edits direct BAR or LUT entries, and commits configuration with `NTB_CTRL_PART_OP_CFG`. Link state is exchanged through `shared_mw` plus message register notifications. Doorbell interrupts call `ntb_db_event()`, while message interrupts clear incoming message status and schedule link checking when message 0 carries link commands.

## Dependencies
The file depends on Switchtec register definitions and infrastructure from `<linux/switchtec.h>`, the NTB core from `<linux/ntb.h>`, PCI resource and IRQ helpers, DMA coherent allocation, `ioread*/iowrite*`, workqueues, and spinlocks. It assumes Switchtec NTB register layouts such as `ntb_info_regs`, `ntb_ctrl_regs`, and `ntb_dbmsg_regs`.

## Integration points
The NTB core consumes `switchtec_ntb_ops` after `ntb_register_device()`. Switchtec core calls the class-interface add/remove hooks and uses `stdev->sndev` plus `stdev->link_notifier`. Upper NTB clients see this file only through generic APIs such as `ntb_mw_set_trans()`, `ntb_peer_db_set()`, and `ntb_spad_read()`.

## Risks
Partition operations are hardware-stateful and use polling with long sleeps; interruption or timeout leaves recovery paths dependent on reset/configure operations. Memory-window addresses must be size-aligned, and direct/LUT index arithmetic depends on reserved LUT counts. Crosslink setup programs BARs, requester IDs, and a reserved LUT window, so incorrect register assumptions can break peer access. Doorbell bits are split differently in normal and crosslink modes, making mask/shift mistakes high impact.

## Test/build signals
Build coverage requires the Switchtec and NTB kernel headers and a configuration that builds this Switchtec NTB driver. Runtime signals are kernel logs such as "NTB device registered", "Using crosslink configuration", link up/down messages, and errors from memory-window, requester-ID, or reserved-LUT configuration. Functional validation comes through generic NTB clients such as pingpong, tool, perf, transport, and MSI tests.

# Research: sources/linux/drivers/usb/gadget/udc/bdc/bdc_dbg.c

## Purpose
This file provides verbose debug dump helpers for the BDC driver when `CONFIG_USB_GADGET_VERBOSE` is enabled. It prints controller registers, endpoint status registers, status-report-ring entries, and endpoint buffer descriptor lists.

## Important APIs and Data Structures
The exported debug functions are `bdc_dbg_regs()`, `bdc_dump_epsts()`, `bdc_dbg_srr()`, and `bdc_dbg_bd_list()`. They inspect `struct bdc`, `struct srr`, `struct bdc_sr`, `struct bdc_ep`, `struct bd_list`, `struct bd_table`, and `struct bdc_bd`.

## Control Flow
Each helper synchronously reads state and emits `dev_vdbg()` messages. Register dump helpers read fixed MMIO offsets. SRR dumping iterates `NUM_SR_ENTRIES`. BD-list dumping walks every table and every descriptor in the endpoint BD list, printing virtual address, DMA address, and descriptor words.

## Dependencies
The file depends on `bdc.h` for register constants, structure definitions, and MMIO helpers, and on `bdc_dbg.h` for declarations. It relies on verbose dynamic-debug/dev-vdbg infrastructure for output.

## Integration Points
Other BDC files call these functions around hardware init, endpoint queueing, endpoint stop, SRR handling, and transfer completion. The Makefile includes this object only for verbose gadget builds; otherwise callers resolve to inline no-ops from `bdc_dbg.h`.

## Risks
Dumping full SRRs and BD lists can be noisy and potentially expensive if called frequently. Because these helpers dereference endpoint descriptor structures directly, they assume callers only dump initialized rings/lists. One format string for `dvcsb` appears malformed (`0x%x08`) and may reduce readability.

## Test and Build Signals
With `CONFIG_USB_GADGET_VERBOSE`, the object should compile and provide the debug symbols. Runtime signals are verbose logs showing register values and descriptor contents when dynamic debug or verbose logging is active.

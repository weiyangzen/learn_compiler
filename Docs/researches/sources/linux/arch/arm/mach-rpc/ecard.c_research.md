# Research: sources/linux/arch/arm/mach-rpc/ecard.c

## Purpose
Implements the Acorn expansion-card subsystem: card discovery, loader execution, chunk-directory parsing, IRQ/FIQ mediation, resource registration, driver matching, and proc/sysfs visibility.

## Important APIs/Data Structures
- Core state includes the global card list `cards`, the slot map `slot_to_expcard[]`, and the asynchronous request channel serviced by `ecard_task()`.
- `struct ecard_request` describes requests executed in the dedicated loader-context thread.
- Mid-level APIs include `ecard_readchunk()`, `ecard_call()`, `ecard_enablefiq()`, `ecard_disablefiq()`, `ecard_address()`, `ecard_register_driver()`, and `ecard_remove_driver()`.
- IRQ mediation uses `ecard_default_ops`, `ecard_chip`, and `ecard_irq_handler()`.
- Resource/model construction centers on `ecard_alloc_card()`, `ecard_probe()`, and driver probe/remove wrappers.

## Control Flow
Initialization creates a dedicated kernel thread with its own MM context so loader code can run against the memory map it expects. Card probing walks slots, reads identification/chunk structures directly or through the loader trampolines, allocates per-card resources, and registers devices on the ecard bus. Expansion backplane IRQs are demultiplexed in `ecard_irq_handler()`, which polls claimed cards for pending status and forwards to the per-card Linux IRQ. Driver registration later matches manufacturer/product IDs against the discovered `ecard_t` instances.

## Dependencies
Depends on the generic device model, procfs, MMU/TLB manipulation, Acorn-specific hardware addressing, IRQ core, DMA/resource APIs, and the local `ecard.h` plus assembly loader helpers.

## Integration Points
This file is the hub for the entire RPC expansion ecosystem. It feeds driver binding, procfs reporting, sysfs attributes, IRQ/FIQ enablement, and resource reservation for podule/network-slot hardware.

## Risks
It contains a large amount of legacy, privileged machinery: vendor loader execution, custom MM setup, chained backplane IRQ logic, and multiple slot address models. Bugs here can corrupt memory maps, hang interrupt handling, or mis-enumerate hardware.

## Test/Build Signals
Builds as a core RPC object. Runtime signals include successful `kecardd` thread setup, expansion-card enumeration in procfs/sysfs, correct IRQ demultiplexing, and successful driver probe for supported podules.

# Research: sources/linux/drivers/accel/ivpu/ivpu_mmu.h

## Purpose
`ivpu_mmu.h` defines the device-wide MMU state containers and exports the MMU control/IRQ API used by the rest of the IVPU driver.

## Important APIs/data structures
- `struct ivpu_mmu_cdtab` stores the base pointer and DMA address of the context-descriptor table.
- `struct ivpu_mmu_strtab` stores the stream-table base, DMA address, encoded register value, and base configuration.
- `struct ivpu_mmu_queue` represents either the MMU command queue or event queue, including base pointer, DMA address, encoded queue base, and producer/consumer counters.
- `struct ivpu_mmu_info` aggregates the mutex, tables, queues, and `on` state bit.
- Exported APIs cover init/enable/disable, context-descriptor set/clear, TLB invalidation, IRQ handlers, event dumping/discard, and per-SSID event suppression.

## Control flow
- This header is declarative; it exposes lifecycle stages rather than implementing them.
- Callers typically initialize once at probe, enable on resume, disable before suspend, and then use descriptor/TLB operations as contexts are mapped or torn down.
- Fault-related functions are intended for interrupt and recovery paths rather than for ordinary mapping fast paths.

## Dependencies
- Forward-declares `struct ivpu_device`; context-descriptor functions also refer to `struct ivpu_mmu_pgtable`, which is defined in `ivpu_mmu_context.h`.
- `struct mutex` usage in `struct ivpu_mmu_info` assumes includers eventually pull in the proper kernel mutex definition through other headers.

## Integration points
- `ivpu_pm.c` uses the lifecycle APIs around suspend/resume.
- `ivpu_mmu_context.c` uses the descriptor and TLB APIs for page-table management.
- IRQ dispatch in the device core routes MMU fault interrupts into the declared handlers.

## Risks
- `on` is just a boolean flag, so callers still need to honor locking and sequencing around actual hardware programming.
- The queue structs expose low-level producer/consumer fields; misuse outside `ivpu_mmu.c` would be dangerous even if it compiled.
- Descriptor APIs operate by SSID, so caller-side SSID mistakes would affect the wrong address space.

## Test/build signals
- Build signal: this header is a contract point between MMU lifecycle, context mapping, IRQ handling, and PM code.
- Validation signals are indirect: successful resume, correct fault routing, and correct TLB invalidation behavior depend on the shapes declared here matching the implementation.

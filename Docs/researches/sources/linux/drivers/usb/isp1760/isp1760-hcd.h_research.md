# Research: sources/linux/drivers/usb/isp1760/isp1760-hcd.h

## Purpose
Defines the private host-controller state and registration contract for the ISP1760 HCD implementation, including PTD slot tracking and on-chip memory layout metadata.

## Important APIs/Data Structures
`struct isp1760_slotinfo` tracks the QH/QTD occupying a hardware slot and its timestamp. `struct isp1760_memory_layout` describes block counts, block sizes, slot count, payload block count, and payload area size for each chip variant. `struct isp1760_memory_chunk` tracks allocator state. `enum isp1760_queue_head_types` separates control, bulk, and interrupt queues. `struct isp1760_hcd` stores the USB HCD, MMIO base, regmap fields, variant flag, memory pool, PTD slots, queue lists, lock, periodic schedule settings, and reset timing.

## Control Flow
The header has no executable flow. When HCD support is enabled, it declares registration, unregistration, and kmem-cache lifecycle functions. When disabled, inline stubs return success or do nothing so common core code can compile.

## Dependencies
Depends on spinlocks, regmap, USB HCD forward declarations, resources, and register-field enums from `isp1760-regs.h`.

## Integration Points
Included by `isp1760-core.h` and `isp1760-hcd.c`. The core fills regmap fields and memory layout before calling `isp1760_hcd_register()`, and the HCD implementation owns all queue, slot, and memory-pool state after registration.

## Risks
Fixed constants such as `ISP176x_BLOCK_MAX` and `ISP176x_BLOCK_NUM` must cover all memory layouts. Queue-head enum indexes must match scheduling assumptions in `isp1760-hcd.c`. Stub functions can hide missing HCD support at compile time, so runtime role decisions must still check Kconfig and USB-disabled state.

## Test/Build Signals
Build signals are successful compilation in host, gadget-only, and dual-role configurations. Runtime signals include allocated slot arrays sized by `memory_layout->slot_num` and memory pool initialization matching chip payload area.

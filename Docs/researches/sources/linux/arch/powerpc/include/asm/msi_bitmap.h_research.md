# Research: sources/linux/arch/powerpc/include/asm/msi_bitmap.h

## Purpose
Defines a simple bitmap allocator for PowerPC MSI hardware interrupt numbers. It encapsulates an OF-associated bitmap, its lock, allocation/free helpers, and device-tree reservation support.

## Important APIs/Data Structures
The main structure is `struct msi_bitmap` with `of_node`, `bitmap`, `lock`, `irq_count`, and `bitmap_from_slab`. Key APIs are `msi_bitmap_alloc_hwirqs()`, `msi_bitmap_free_hwirqs()`, `msi_bitmap_reserve_hwirq()`, `msi_bitmap_reserve_dt_hwirqs()`, `msi_bitmap_alloc()`, and `msi_bitmap_free()`.

## Control Flow
Runtime flow is allocator-oriented: initialize a bitmap for a controller, optionally reserve hardware IRQs described by device tree, allocate contiguous or counted hwirq slots for devices, and release them when no longer needed.

## Dependencies
Dependencies include OF device nodes, IRQ numbering infrastructure, and spinlocks. The header assumes a backing implementation that understands the PowerPC MSI reservation patterns encoded in firmware data.

## Integration Points
Integration points include MPIC and other interrupt-controller drivers that need MSI vector management tied to a device-tree-described interrupt domain.

## Risks
Risk is mostly allocation-policy correctness. Reservation must align with firmware-reserved vectors, and incorrect freeing or double allocation will collide device interrupts. Because this is bitmap-based, subtle off-by-one mistakes are easy to make in implementations.

## Test/Build Signals
Build signals are compile coverage in MSI-capable controller drivers. Runtime validation should include reserve-from-DT behavior, concurrent allocation/free, and device MSI bring-up on hardware using this allocator.

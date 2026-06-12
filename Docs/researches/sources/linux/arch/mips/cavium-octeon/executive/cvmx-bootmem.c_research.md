# Research: sources/linux/arch/mips/cavium-octeon/executive/cvmx-bootmem.c

## Purpose
Implements the Octeon boot-time physical memory allocator used by executive code and other low-level subsystems. The allocator manages a bootloader-provided free list, supports named allocations, and exposes both pointer-returning wrappers and physical-address APIs.

## Important APIs/Data Structures
- `static struct cvmx_bootmem_desc *cvmx_bootmem_desc`: process-wide descriptor pointer initialized by `cvmx_bootmem_init()`.
- Free-list helpers `cvmx_bootmem_phy_set_size()`, `cvmx_bootmem_phy_set_next()`, `cvmx_bootmem_phy_get_size()`, and `cvmx_bootmem_phy_get_next()` manipulate in-memory block headers through XKPHYS reads and writes.
- Public allocation entry points include `cvmx_bootmem_alloc_named()`, `cvmx_bootmem_alloc_named_range()`, `cvmx_bootmem_alloc_address()`, `cvmx_bootmem_phy_alloc()`, and `cvmx_bootmem_phy_named_block_alloc()`.
- Named-block support depends on `struct cvmx_bootmem_named_block_desc` and the descriptor fields read through `CVMX_BOOTMEM_NAMED_GET_FIELD()`.

## Control Flow
`cvmx_bootmem_init()` caches the boot descriptor pointer in a directly usable address form. `cvmx_bootmem_phy_alloc()` validates version, size, range, and alignment, then walks the free list using first-fit logic, splitting list nodes when the allocation lands inside a block. `__cvmx_bootmem_phy_free()` reinserts a physical block into the sorted free list and coalesces adjacent entries. Named allocation takes the bootmem lock, checks for duplicate names and an unused descriptor slot, allocates physical memory, then records name, base, and size atomically. `cvmx_bootmem_alloc_named_range_once()` first reuses an existing named block, otherwise allocates and zeroes or custom-initializes it.

## Dependencies
Relies on `cvmx_read64_uint64()`, `cvmx_write64_uint64()`, `cvmx_phys_to_ptr()`, `cvmx_ptr_to_phys()`, `cvmx_spinlock_lock()`, `cvmx_spinlock_unlock()`, `memset()`, `strncmp()`, and `strscpy()`. The code assumes the bootloader laid out `struct cvmx_bootmem_desc` and the named-block table exactly as expected.

## Integration Points
This allocator underpins other executive modules that reserve persistent state in boot memory, notably command queues via named blocks. It also exports reusable lookup and one-time allocation helpers through `EXPORT_SYMBOL`.

## Risks
Version checks reject descriptor major versions above 3, so firmware/kernel mismatches fail hard. The allocator depends on a consistent singly linked free list; corruption in `head_addr`, `next`, or `size` will poison later allocations. Range math is sensitive to alignment and wraparound. Named-block operations require atomic locking discipline because they combine lookup, allocation/free, and descriptor updates.

## Test/Build Signals
Build-time signals are the exported symbols and the strong dependence on `cvmx-bootmem.h` layout constants. Runtime signals are `cvmx_dprintf()` error messages for version mismatch, bad list ordering, and failed named-block setup. There are no self-tests in the file; successful consumers generally observe non-`NULL` pointers or nonnegative physical addresses.

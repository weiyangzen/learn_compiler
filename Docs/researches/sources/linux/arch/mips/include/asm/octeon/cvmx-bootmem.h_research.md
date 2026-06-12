# Research: sources/linux/arch/mips/include/asm/octeon/cvmx-bootmem.h

## Purpose
This header declares the Octeon boot-memory allocator ABI and API. It exposes the free-list metadata layout shared with the bootloader plus functions for allocate-only physical allocation, named block management, and explicit allocator locking.

## Important APIs/Data Structures
- ABI constants: `CVMX_BOOTMEM_NAME_LEN`, `CVMX_BOOTMEM_NUM_NAMED_BLOCKS`, `CVMX_BOOTMEM_ALIGNMENT_SIZE`, and `CVMX_BOOTMEM_FLAG_*`.
- Metadata structures: `struct cvmx_bootmem_block_header`, `struct cvmx_bootmem_named_block_desc`, and `struct cvmx_bootmem_desc`.
- Public APIs include `cvmx_bootmem_init`, `cvmx_bootmem_alloc_address`, `cvmx_bootmem_alloc_named`, `cvmx_bootmem_alloc_named_range`, `cvmx_bootmem_alloc_named_range_once`, `cvmx_bootmem_free_named`, `cvmx_bootmem_find_named_block`, `cvmx_bootmem_phy_alloc`, `cvmx_bootmem_phy_named_block_alloc`, `__cvmx_bootmem_phy_free`, `cvmx_bootmem_lock`, `cvmx_bootmem_unlock`, and `cvmx_bootmem_get_desc`.

## Control Flow
The implementation is external, but the API shape shows the expected flow: initialize from the bootloader descriptor, allocate from free ranges with alignment and optional address constraints, optionally register blocks in the global named table, and free only through carefully matched named or physical-free paths. `*_range_once` adds a single-creation path with optional initializer callback.

## Dependencies
- Layout is shared with bootloader assembly, which is why structure changes are tightly constrained.
- Endian-sensitive member ordering is embedded in `struct cvmx_bootmem_desc`.
- Locking semantics depend on callers honoring `CVMX_BOOTMEM_FLAG_NO_LOCKING` only when they hold the global allocator lock.

## Integration Points
- Early userspace or executive initialization calls `cvmx_bootmem_init()` using the bootloader-provided memory descriptor.
- Shared named blocks underpin global state exchange across Octeon software components.
- Other CVMX subsystems can reserve physically constrained memory through the `phy_*` APIs.

## Risks
- The allocator is described as allocate-only in the common path; the few free APIs must be used carefully to avoid list corruption.
- `__cvmx_bootmem_phy_free()` requires the exact original size, which is an easy misuse point.
- ABI constants such as `CVMX_BOOTMEM_NAME_LEN` and descriptor field order are compatibility-sensitive.
- Callers that disable locking incorrectly can corrupt allocator state under SMP contention.

## Test/Build Signals
- Build validation is successful linkage against the allocator implementation.
- Runtime validation includes named-block create/find/free cycles, constrained physical allocations, and integrity of the shared descriptor across multiple consumers.

# Research: sources/linux/lib/test_debug_virtual.c

## Purpose
- Tests `CONFIG_DEBUG_VIRTUAL` checks by invoking `virt_to_phys()` on a vmalloc-base virtual address and on a normal `kzalloc` allocation, then reporting the resulting physical addresses.

## Important APIs/Data Structures
- `struct foo` is a minimal allocation target used to obtain a slab-backed virtual address.
- `test_debug_virtual_init()` performs the vmalloc and slab address translations and emits `pr_info()` output.
- `test_debug_virtual_exit()` frees the global `foo` allocation.
- `module_init()` and `module_exit()` make the test loadable as a kernel module.

## Control Flow
- On module load, the code casts `VMALLOC_START` to a pointer and calls `virt_to_phys()` to exercise debug virtual checking.
- It then allocates `foo`, translates that address, logs both address pairs, and returns success unless allocation fails.
- On module unload, the slab allocation is released.

## Dependencies
- Uses memory-management headers for `VMALLOC_START`, `virt_to_phys()`, and allocation helpers.
- Includes architecture page headers and MIPS boot info conditionally, reflecting architecture-specific virtual address layouts.

## Integration Points
- Integrates with the kernel module loader as a small diagnostic module for virtual-to-physical translation behavior.
- The output is observed through the kernel log and debug virtual warnings rather than through a selftest result file.

## Risks
- The intentional `virt_to_phys(VMALLOC_START)` call may trigger warnings or faults on architectures where debug virtual checks are strict.
- The test is architecture-sensitive because virtual address classes and `virt_to_phys()` validity rules differ.

## Test/Build Signals
- Build signal is successful module compilation with `CONFIG_DEBUG_VIRTUAL` relevant headers available.
- Runtime signal is kernel log output showing physical-address formatting, plus any expected debug warning for invalid virtual address translation.

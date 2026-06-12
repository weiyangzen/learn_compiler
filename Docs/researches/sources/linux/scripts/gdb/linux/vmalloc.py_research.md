# Research: sources/linux/scripts/gdb/linux/vmalloc.py

## Purpose
`vmalloc.py` implements `lx-vmallocinfo`, a GDB command that prints vmalloc/vmap area information comparable to `/proc/vmallocinfo`.

## Important APIs/Data Structures
When `CONFIG_MMU` is enabled, the file caches `struct vmap_area`. `is_vmalloc_addr(x)` uses `mm.page_ops()` bounds to classify vmalloc addresses. `LxVmallocInfo` prints vmap ranges, sizes, callers, pages, physical addresses, and flags.

## Control Flow
The command checks MMU support, reads `nr_vmap_nodes`, iterates each `vmap_nodes[i].busy.head` list, distinguishes `vm_map_ram` entries with no `vm_struct`, and prints fields from `vm_struct` for normal vmalloc areas. It annotates flags such as ioremap, vmalloc, vmap, user, dma-coherent, and vmalloc-backed page arrays.

## Dependencies
The module depends on `linux.lists`, `linux.utils`, `linux.stackdepot`, `linux.constants`, and `linux.mm`, though stack depot is imported but not used in this file. It expects globals `nr_vmap_nodes` and `vmap_nodes`.

## Integration Points
It relies on `mm.py` for architecture-specific vmalloc range bounds and KASAN tag handling. The command is loaded by `vmlinux-gdb.py`.

## Risks
The script is tied to the current vmap node/list layout. Live mutation of vmap lists can make output inconsistent. `is_vmalloc_addr(v['pages'])` assumes the pages pointer can be treated as an address in the same address-space helper.

## Test/Build Signals
Compare `lx-vmallocinfo` with `/proc/vmallocinfo` on a target with known vmalloc, vmap, and ioremap regions. Also check behavior when `CONFIG_MMU` is disabled.

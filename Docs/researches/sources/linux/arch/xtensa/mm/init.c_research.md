# Research: sources/linux/arch/xtensa/mm/init.c

**Purpose**
Performs Xtensa memory sizing, zone-limit setup, optional memmap command-line parsing, and virtual layout reporting.

**Important APIs/Data Structures**
- `bootmem_init()`, `arch_zone_limits_init()`, and `zones_init()`.
- Early param parser `parse_memmap_opt()` / `parse_memmap_one()`.
- Architecture `protection_map[]` and `DECLARE_VM_GET_PAGE_PROT` under `CONFIG_MMU`.

**Control Flow**
`bootmem_init()` reserves unusable low memory, imports DT reserved memory, derives low/high PFN limits, runs early memtest, sets memblock allocation limits, and reserves CMA. `zones_init()` currently prints the virtual layout. Separately, the `memmap=` parser can add or reserve ranges before normal allocation begins. Under MMU builds the file defines the VM protection lookup table used by generic page-protection helpers.

**Dependencies**
- Linux memblock, highmem, DMA contiguous reserve, FDT reserved-memory scanning, and generic MM definitions.
- Xtensa section/page/system-memory constants.

**Integration Points**
- Called from `kernel/setup.c` between early reservation and later paging setup.
- Its PFN values feed zone setup and the rest of the Xtensa MMU code.

**Risks**
- Wrong PFN derivation or memmap parsing corrupts the system’s view of available RAM early enough that later symptoms are misleading.
- Protection-map mistakes change user/kernel permission semantics globally.

**Test/Build Signals**
- Build signal: `protection_map` exists only with `CONFIG_MMU`.
- Runtime signal: `print_vm_layout()` emits a detailed boot-time memory map, and `memblock_dump_all()` exposes reserved-memory state.

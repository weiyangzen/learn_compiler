# Research: sources/linux/arch/x86/mm/cpu_entry_area.c

## Purpose
Builds and maps the per-CPU CPU-entry-area virtual region used for entry stacks, GDT/TSS mappings, exception stacks, and related per-CPU entry-time data structures.

## Important APIs/Data Structures
- Exports `get_cpu_entry_area()`, `cea_set_pte()`, and `setup_cpu_entry_areas()`.
- Uses per-CPU storage like `entry_stack_storage`, `exception_stacks`, `_cea_offset`, and `cea_exception_stacks`.
- Central structures are `struct cpu_entry_area`, `struct exception_stacks`, and `struct tss_struct`.

## Control Flow
- `init_cea_offsets()` either assigns deterministic per-CPU slots or randomizes them when KASLR is enabled.
- `get_cpu_entry_area()` computes the virtual base of a CPU’s entry area.
- `cea_set_pte()` installs a PTE and marks it global when appropriate.
- `setup_cpu_entry_area()` maps the GDT, entry stack, TSS, exception stacks, and optional debug-store regions for one CPU, with architecture-specific permissions for 32-bit vs 64-bit.
- `setup_cpu_entry_areas()` initializes offsets, prepares page tables on 32-bit, iterates all possible CPUs, and finally synchronizes the initial page table.

## Dependencies
- Includes per-CPU, kcore, pgtable, fixmap, descriptor, KASAN, and setup headers.
- Uses helpers such as `kasan_populate_shadow_for_vaddr()`, `per_cpu_ptr_to_phys()`, `set_pte_vaddr()`, `populate_extra_pte()`, and `sync_initial_page_table()`.

## Integration Points
- This is core x86 entry-path infrastructure and is always built via `arch/x86/mm/Makefile`.
- Its mappings are later visible to `dump_pagetables.c` through the CPU-entry-area address markers.
- Exception-entry, VMX, SEV-ES/VC stack handling, and debug-store support all rely on the layout established here.

## Risks
- The file manipulates early page tables and privileged entry structures; mistakes can cause boot failures or hard-to-debug triple faults.
- 32-bit and 64-bit behavior differs materially, especially around GDT/TSS writeability and page-table setup.
- The randomized CPU-entry-area offsets must remain collision-free across all possible CPUs.

## Test/Build Signals
- No standalone tests.
- Strong build-time signals come from multiple `BUILD_BUG_ON()` assertions; runtime validation is largely “system boots and handles entries/exceptions correctly.”

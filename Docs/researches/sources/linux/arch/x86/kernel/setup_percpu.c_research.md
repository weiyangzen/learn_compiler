# Research: sources/linux/arch/x86/kernel/setup_percpu.c

## Purpose
Initializes x86 per-CPU storage during early boot. The file chooses an allocation strategy for the first percpu chunk, computes per-CPU offsets, installs x86-specific segment state for percpu access, and migrates early CPU topology mappings into the permanent percpu area.

## Important APIs and Data Structures
- `__per_cpu_offset[]`, `cpu_number`, and `this_cpu_off` are the core exported x86 percpu location records.
- `setup_per_cpu_areas()` is the main entry point.
- `pcpu_embed_first_chunk()` and `pcpu_page_first_chunk()` come from the generic percpu allocator and implement the two allocation strategies.
- `pcpu_cpu_distance()` and `pcpu_cpu_to_node()` provide NUMA hints to the allocator.
- `setup_percpu_segment()` writes the x86_32 GDT percpu descriptor.

## Control Flow
`setup_per_cpu_areas()` logs CPU/node sizing, optionally forces page-based percpu allocation on 32-bit NUMA systems, then tries the embedded allocator first unless explicitly overridden. On failure it falls back to page allocation and panics only if both fail. After allocation it computes `delta` from `pcpu_base_addr`, fills each CPU's offset and cached CPU number, copies early APIC/ACPI/NUMA maps into final percpu slots, and switches the boot CPU to the new GDT/percpu base. It then retires the early static pointers, builds node-to-cpumask state, allocates local cpu masks, and re-syncs kernel page tables so SMP boot code can access the new mappings.

## Dependencies
Depends on generic percpu infrastructure, early NUMA topology (`early_cpu_to_node()`), x86 descriptor/GDT helpers, early APIC and ACPI ID maps, and boot-time page-table synchronization helpers.

## Integration Points
Called from x86 boot setup before CPU hotplug and SMP bring-up proceed. The exported percpu symbols are consumed broadly across the architecture and by modules. `switch_gdt_and_percpu_base()` ties this file directly to later CPU entry and context setup.

## Risks
Incorrect offsets or segment descriptors break nearly every percpu access and usually fail catastrophically very early. The allocator choice on 32-bit NUMA is subtle: sparse unit mappings can exhaust vmalloc space. The file also has ordering requirements around when early maps are copied and when the boot CPU switches to the permanent percpu base.

## Test/Build Signals
Boot-time logs from `setup_per_cpu_areas()` and later successful SMP/percpu use are the main runtime signals. Failures typically appear as early boot panics, percpu allocation warnings, or secondary CPU startup issues. Build coverage depends on `CONFIG_SMP`, `CONFIG_NUMA`, `CONFIG_X86_32`, and `CONFIG_X86_LOCAL_APIC`.

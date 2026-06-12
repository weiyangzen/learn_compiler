# Research: sources/linux/arch/um/kernel/physmem.c

## Purpose
- Implements UML physical-memory backing by mapping a temporary host file, publishing `phys_mapping`, and parsing the `mem=` boot parameter.

## Important APIs/Data Structures
- Primary callable surface includes `map_memory`, `setup_physmem`, `phys_mapping`, `uml_mem_setup`.
- Exported symbols are `high_physmem`, `phys_mapping`.
- Lifecycle or registration hooks appear via `__uml_setup("mem=", uml_mem_setup,
"mem=<Amount of desired ram>\n"
"    This controls how much \"physical\" memory the kernel allocates\n"
"    for the system. The size is specified as a number followed by\n"
"    one of 'k', 'K', 'm', 'M', which have the obvious meanings.\n"
"    This is not related to the amount of memory in the host.  It can\n"
"    be more, and the excess, if it's ever used, will just be swapped out.\n"
"	Example: mem=64M\n\n"
)`.

## Control Flow
- `uml_mem_setup()` parses the `mem=` command-line parameter into `physmem_size`, which then drives `setup_physmem()` during early boot.
- `setup_physmem()` creates the backing host memory file, maps the usable portion after the kernel image, copies the syscall stub page into the backing store, and publishes the resulting memblock/PFN ranges.
- At runtime `map_memory()` and `phys_mapping()` provide the basic translation and mapping services used when UML needs to turn a guest physical address back into a host FD plus offset.

## Dependencies
- It directly includes `linux/module.h`, `linux/memblock.h`, `linux/mm.h`, `linux/pfn.h`, `asm/page.h`, `asm/sections.h`, `as-layout.h`, `init.h`, which indicates whether it depends mainly on generic kernel helpers, UML shared glue, or host-side wrappers.
- Kernel-core dependencies show how this file plugs UML into generic Linux subsystems such as memory management, IRQ handling, boot parameter parsing, or procfs.

## Integration Points
- This file is the backing-store half of UML memory management; `mem.c`, page-table code, and any code that needs host mappings depend on it.
- It consumes layout constants from `as-layout.h` and the low-level `os_map_memory()` / `create_mem_file()` host abstraction from `os.h`.
- The exported `phys_mapping()` symbol is the narrow interface that other files use to translate physical addresses into something the host process can map or protect.

## Risks
- Address arithmetic is central here because the requested memory size includes the kernel image while the host mapping begins after the reserved executable range.
- Any failure in creating or mapping the backing file is fatal very early in boot, so diagnostics and cleanup are intentionally simple but leave little room for recovery.
- The copied syscall-stub page is a special-case synchronization point; if its source range or page size assumptions drift, user tasks can inherit a broken syscall trampoline.

## Test/Build Signals
- Registration/build signals include `__uml_setup("mem=", uml_mem_setup,
"mem=<Amount of desired ram>\n"
"    This controls how much \"physical\" memory the kernel allocates\n"
"    for the system. The size is specified as a number followed by\n"
"    one of 'k', 'K', 'm', 'M', which have the obvious meanings.\n"
"    This is not related to the amount of memory in the host.  It can\n"
"    be more, and the excess, if it's ever used, will just be swapped out.\n"
"	Example: mem=64M\n\n"
)`, which shows how the file enters UML boot or module setup.
- Link-time visibility is signaled by exports `high_physmem`, `phys_mapping`.
- The file contains no dedicated self-test logic, so validation comes from successful UML builds and the subsystem behavior that exercises these entry points at boot or runtime.

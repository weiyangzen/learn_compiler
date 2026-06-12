# Research: sources/linux/arch/xtensa/mm/Makefile

**Purpose**
Defines which Xtensa MM subsystem objects are built for each configuration and disables KASAN instrumentation on early-memory-critical files.

**Important APIs/Data Structures**
- Always builds `init.o` and `misc.o`.
- Conditionally adds `fault.o`, `cache.o`, `ioremap.o`, `mmu.o`, `tlb.o`, `highmem.o`, and `kasan_init.o`.
- Sets `KASAN_SANITIZE_* = n` for selected low-level files.

**Control Flow**
Kbuild includes the baseline MM objects, then expands the architecture feature set under `CONFIG_PFAULT`, `CONFIG_MMU`, `CONFIG_HIGHMEM`, and `CONFIG_KASAN`. Sanitizer suppression prevents recursive or invalid instrumentation in files that bring up the MMU/KASAN itself.

**Dependencies**
- Kbuild config symbols only.

**Integration Points**
- Controls which MM features the rest of the Xtensa port can assume are present.
- Sanitizer suppression is part of the contract for `fault.c`, `kasan_init.c`, and `mmu.c`.

**Risks**
- Incorrect object selection changes architectural behavior drastically across configs.
- Removing the sanitizer exclusions can make early boot unrecoverable.

**Test/Build Signals**
- Build signal: object inclusion/exclusion and sanitizer flags are the only effect.
- No runtime signal apart from the presence of the linked code paths.

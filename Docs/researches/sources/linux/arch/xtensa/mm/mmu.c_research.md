# Research: sources/linux/arch/xtensa/mm/mmu.c

**Purpose**
Initializes Xtensa MMU registers, KIO mappings, and highmem fixed mappings/page tables needed after early boot.

**Important APIs/Data Structures**
- Per-CPU `asid_cache` initialization.
- `paging_init()`, `init_mmu()`, `init_kio()`, and highmem helper `init_pmd()`.
- `fixedrange_init()` for fixmap/PKMAP PMD setup.

**Control Flow**
On MMU initialization the file resets TLB configuration registers when needed, programs the KIO mapping, flushes all TLBs, seeds the kernel ASID register, and points `PTEVADDR` at the page-table region. Later `paging_init()` allocates PMD/PTE tables for fixmap and pkmap ranges and calls `kmap_init()` when highmem is enabled.

**Dependencies**
- Linux memblock/percpu/slab helpers and Xtensa TLB/MMU register helpers.
- Optional `xtensa_kio_paddr` exported from `kernel/setup.c` when DT can move the IO window.

**Integration Points**
- Called early from `kernel/setup.c`; cooperates with `mm/highmem.c`, `mm/tlb.c`, and `mm/ioremap.c`.
- The KIO reprogramming path must match platform/device-tree setup.

**Risks**
- Programming MMU/TLB config registers incorrectly can break all virtual memory before diagnostics are stable.
- Highmem PMD setup assumes a fixed layout and low-memory allocator availability very early in boot.

**Test/Build Signals**
- Build signal: KASAN sanitization is disabled for this file in `mm/Makefile` because it runs before normal instrumentation assumptions hold.
- Runtime signal: mostly silent apart from `pr_debug` PMD setup traces; failures typically crash early boot.

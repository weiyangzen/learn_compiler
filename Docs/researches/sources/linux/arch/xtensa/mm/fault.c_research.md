# Research: sources/linux/arch/xtensa/mm/fault.c

**Purpose**
Handles Xtensa page faults, including kernel-vmalloc fault synchronization and exception-table fixups for kernel faults.

**Important APIs/Data Structures**
- `do_page_fault()` main fault handler.
- `vmalloc_fault()` kernel-space synchronization helper.
- `bad_page_fault()` fatal or fixup path for kernel faults.

**Control Flow**
`do_page_fault()` classifies the access as write/execute/read, handles kernel-vmalloc faults specially by mirroring top-level page-table entries from `init_mm`, rejects faults when no user context is available, and otherwise looks up the VMA and calls `handle_mm_fault()`. It translates VM fault outcomes into retry, `SIGSEGV`, `SIGBUS`, OOM handling, or kernel fatal paths. `bad_page_fault()` first checks the exception table and only oopses if no fixup exists.

**Dependencies**
- Linux MM/VMA fault machinery, perf page-fault accounting, uaccess helpers, and Xtensa trap register definitions.
- Exception-table support from the generic kernel.

**Integration Points**
- Referenced from trap dispatch in `kernel/traps.c`.
- Relies on MMU context and page-table setup from `mm/mmu.c` and `mm/init.c`.

**Risks**
- Fault classification mixes Xtensa-specific `EXCCAUSE` values with Linux VM permissions; a mismatch causes wrong signal delivery or unauthorized access.
- The vmalloc synchronization path touches top-level page tables directly and is only safe under the expected kernel virtual layout.

**Test/Build Signals**
- Build signal: most of the interesting behavior is meaningful only under `CONFIG_MMU`/`CONFIG_PFAULT`.
- Runtime signal: kernel faults print the failing virtual address, PC, and return address before calling `die()`.

# Research: sources/linux/arch/xtensa/kernel/syscall.c

**Purpose**
Defines the Xtensa syscall table and the small set of architecture-specific syscall wrappers or MMU-sensitive helpers.

**Important APIs/Data Structures**
- `sys_call_table[]` populated from generated `asm/syscall_table.h`.
- `xtensa_shmat()` wrapper returning the attached address as the syscall result.
- `xtensa_fadvise64_64()` argument-order shim.
- `arch_get_unmapped_area()` shared-mapping placement policy under `CONFIG_MMU`.

**Control Flow**
Most work is declarative: the generated syscall table binds syscall numbers to entry points. Xtensa-specific wrappers only fix calling conventions. `arch_get_unmapped_area()` handles `MAP_FIXED` validation, shared-mapping color alignment, VMA iteration from the requested base, and final `TASK_SIZE` bounds checking.

**Dependencies**
- Generated syscall header from `kernel/syscalls/Makefile`.
- Linux VM, SHM, file, and syscall helpers.
- Xtensa MMU constants such as `SHMLBA` and `TASK_UNMAPPED_BASE`.

**Integration Points**
- Low-level syscall entry code dispatches through `sys_call_table`.
- Mapping placement affects shared-memory behavior observed by generic VM and SHM subsystems.

**Risks**
- Shared mapping color alignment is architecture-specific; regressions cause aliasing/cache coherency failures rather than obvious functional errors.
- The syscall table is generated, so stale headers can misbind numbers after syscall-table edits.

**Test/Build Signals**
- Build signal: depends on generated `asm/syscall_table.h` and only compiles `arch_get_unmapped_area()` with `CONFIG_MMU`.
- Runtime signal: failures show up as wrong syscall dispatch or bad mmap/shmat placement rather than dedicated self-tests.

# Research: sources/linux/arch/s390/kernel/entry.h

## Purpose
Defines the C-visible contract for the s390 entry layer: assembly entry points, exception/IRQ helpers, special syscalls, stack helpers, and amode31 section markers shared across architecture code.

## Important APIs/Data Structures
- Entry symbol declarations: `system_call`, `pgm_check_handler`, `ext_int_handler`, `io_int_handler`, `mcck_int_handler`, `restart_int_handler`, `early_pgm_check_handler`.
- Assembly/C bridge helpers: `__switch_to_asm`, `__ret_from_fork`, `__do_pgm_check`, `__do_syscall`, `__do_early_pgm_check`.
- Exception and signal helpers: `do_protection_exception`, `do_dat_exception`, `do_secure_storage_access`, `handle_signal32`, `kernel_stack_invalid`, `die`.
- s390-specific syscalls: `sys_s390_guarded_storage`, `sys_s390_pci_mmio_read/write`, `sys_s390_sthyi`, `sys_s390_runtime_instr`.
- Special linker markers: `_samode31`, `_eamode31`, amode31 exception tables, and `__amode31_data`/`__amode31_ref` section attributes.

## Control Flow
- The header itself has no executable control flow.
- It is used by assembly files (`entry.S`, `mcount.S`) and C files (`ftrace.c`, `kprobes.c`, `guarded_storage.c`, `ipl.c`) to agree on symbol names and helper prototypes.
- The declared stack allocation helpers and amode31 markers support runtime control paths implemented elsewhere.

## Dependencies
- Pulls in `linux/percpu.h`, `linux/types.h`, `linux/signal.h`, `asm/extable.h`, `asm/ptrace.h`, and `asm/idle.h`.
- Relies on architecture types such as `struct pt_regs`, `struct task_struct`, and `struct exception_table_entry`.

## Integration Points
- Assembly entry code exports the symbols named here, and higher-level architecture code calls the C helpers declared here.
- `ftrace.c` and `kprobes.c` include it to reference stack helpers and syscall/exception interfaces without duplicating declarations.
- The amode31 section annotations integrate with linker scripts and compatibility-mode exception handling.

## Risks
- This header is pure contract surface; stale prototypes or missing declarations can cause subtle ABI drift between assembly and C.
- The amode31 linker markers are easy to break accidentally because the type system cannot validate section placement semantics.
- Any mismatch in parameter ordering for syscall/exception handlers can produce silent corruption rather than compile-time errors.

## Test/Build Signals
- Primary build signal is compiler and linker agreement across all architecture objects that include this header.
- Breakage usually appears as unresolved symbols, calling-convention mismatches, or impossible runtime behavior in entry/exception paths.
- There are no direct tests; this file is validated indirectly by the components that consume its declarations.

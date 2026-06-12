# Research: sources/linux/arch/arm/kernel/traps.c

## Purpose
This file is the main ARM exception/trap handler implementation. It formats oopses, manages undefined-instruction hook dispatch, implements ARM private syscalls, initializes vectors/kuser helpers, and handles several fatal or debug exception paths.

## Important APIs/data structures
- Diagnostics: `dump_backtrace_entry()`, `dump_mem()`, `dump_instr()`, `dump_backtrace()`, `show_stack()`, `die()`, `arm_notify_die()`.
- Oops serialization: `oops_begin()`, `oops_end()`.
- Undef-hook framework: `register_undef_hook()`, `unregister_undef_hook()`, `call_undef_hook()`, `do_undefinstr()`.
- ARM private syscall handler: `arm_syscall()`.
- Misc fault handlers: `bad_mode()`, `baddataabort()`, `__div0()`, `abort()`.
- Vector/kuser setup: `kuser_init()`, `early_trap_init()`, `spectre_bhb_update_vectors()`.
- VMAP overflow support: `allocate_overflow_stacks()`, `handle_bad_stack()`, `arch_sync_kernel_mappings()`.
- Global structures: undef-hook list/spinlock, `vectors_page`, per-CPU overflow stacks, `user_debug`.

## Control flow
Fault reporting flows through `arm_notify_die()`: user faults become queued signals with trap/error metadata, kernel faults become oopses via `die()`. Oops handling serializes output across CPUs, prints module/register/stack/backtrace/instruction state, taints the kernel, and may panic or kill the current task.

`do_undefinstr()` fetches the trapped instruction from kernel or userspace in ARM or Thumb form, composes wide Thumb instructions when needed, tries registered undef hooks, and if none handle it delivers `SIGILL` or oopses. This hook chain underpins software breakpoints, SWP emulation, TLS emulation, and temporary TCM access traps.

`arm_syscall()` handles the ARM private syscall range for branch-through-zero, breakpoints, cacheflush, 26/32-bit mode switches, and TLS get/set, with undefined/private calls either returning `-ENOSYS` in a small reserved window or triggering `SIGILL`.

Vector initialization poisons the vectors page, copies vector/stub/kuser content, optionally updates vectors for Spectre BHB mitigations, and flushes I-cache visibility.

## Dependencies
- Broad reliance on signal delivery, bug reporting, kexec, kprobes, ARM unwind/stacktrace/TLS/cacheflush helpers, and spectre infrastructure.
- Uses entry-text and vectors content supplied by assembly files elsewhere in the ARM tree.

## Integration points
- Central trap backend for nearly every ARM exception path.
- Provides shared undef-hook infrastructure consumed by `ptrace.c`, `swp_emulate.c`, `tcm.c`, and TLS emulation logic.
- Works with `spectre.c` through vector mitigation state and with `process.c` for register formatting.

## Risks
- Exception handling is one of the most failure-sensitive areas; reentrancy, bad stack state, or incorrect instruction decode can turn recoverable faults into panics.
- Vector patching and kuser helper layout are ABI- and security-sensitive.
- The private syscall space includes legacy behavior that must remain compatible.

## Test/build signals
- Config gates include `CONFIG_ARM_UNWIND`, `CONFIG_GENERIC_BUG`, `CONFIG_TLS_REG_EMUL`, `CONFIG_KUSER_HELPERS`, `CONFIG_HARDEN_BRANCH_HISTORY`, `CONFIG_VMAP_STACK`, `CONFIG_IRQSTACKS`, and debug-user options.
- Runtime signals include oops formatting, successful software breakpoint/SWP/TLS emulation, valid vector installation, and sysfs vulnerability reporting remaining mitigated after vector updates.

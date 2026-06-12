# Research: sources/linux/arch/x86/mm/fault.c

## Purpose
Implements the x86 page-fault handler stack. The file splits faults into kernel-space and user-space paths, handles x86-specific errata and special cases, produces diagnostics, integrates tracing/MMIO fault interception, and delegates recoverable faults into the core MM fault machinery.

## Important APIs/data structures
- `exc_page_fault()`: raw IDT entrypoint that reads CR2/FRED event data, handles KVM async page faults, enters irq context, and calls `handle_page_fault()`.
- `handle_page_fault()`: top-level dispatcher; emits tracepoints, lets `kmmio_fault()` consume MMIO tracing faults, then routes to `do_kern_addr_fault()` or `do_user_addr_fault()`.
- `do_kern_addr_fault()`: handles faults on kernel-controlled addresses, including x86-32 vmalloc synchronization races, F00F workaround, stale-TLB permission faults, kprobe filtering, and final bad-area processing.
- `do_user_addr_fault()`: main user-address fault engine; validates fault type, handles SMAP/vsyscall/RCU VMA-lock fast path, falls back to mmap lock path, and interprets `handle_mm_fault()` results.
- `access_error()`, `bad_area_access_error()`, `do_sigbus()`, `bad_area_nosemaphore()`: translate fault conditions into `SIGSEGV`, `SIGBUS`, pkey, hwpoison, or kernel oops paths.
- Global state: `pgd_lock`, `pgd_list` for x86 page-table synchronization; `show_unhandled_signals`; tracepoint definitions from `trace/events/exceptions.h`.

## Control flow
`exc_page_fault()` obtains the fault address and short-circuits KVM asynchronous PF delivery. The common handler traces the fault, lets mmiotrace/kmmio consume it if active, then classifies the address using `fault_in_kernel_space()`.

Kernel-space faults go through `do_kern_addr_fault()`. On 32-bit, it first tries `vmalloc_fault()` to copy missing vmalloc PMD/PTE state from `init_mm` into the current top-level tables without taking locks. Failing that, it checks old CPU workarounds (`is_f00f_bug()`), lazy-TLB permission upgrades via `spurious_kernel_fault()`, and kprobe interactions, then drops into `bad_area_nosemaphore()` which either fixes up extable-covered faults or oopses.

User-address faults in `do_user_addr_fault()` first reject impossible cases such as kernel instruction fetches from user memory, reserved-bit faults, SMAP violations, disabled fault handling, or missing `mm`. For ordinary user faults it enables interrupts, builds `FAULT_FLAG_*`, optionally emulates vsyscall access, tries the VMA-lock fast path (`lock_vma_under_rcu()` plus `handle_mm_fault()`), and falls back to the full mmap-lock retry path if necessary. Final `VM_FAULT_*` outcomes trigger success, retry, OOM handling, `SIGBUS`, or `SIGSEGV`.

## Dependencies
- Core MM: `handle_mm_fault()`, VMA locking helpers, `find_and_lock_vma()`-style interfaces, `pagefault_out_of_memory()`, hwpoison signal helpers.
- x86 exception/platform code: `read_cr2()`, FRED accessors, kprobe fault hooks, extable fixups, CR3/pgtable walkers, SMAP/PKU/SGX feature checks.
- Instrumentation/debug: exception tracepoints, perf software page-fault event, EFI crash handling, KFENCE, KMMIO/MMIOTRACE, KVM async PF.
- Special mappings/interfaces: vsyscall emulation, VDSO exception fixups, vmalloc synchronization, SNP RMP dump support.

## Integration points
- Supplies the architecture #PF entrypoint used by x86 trap code.
- Calls into the generic MM fault subsystem and relies on VMA lock retry conventions.
- Synchronizes vmalloc mappings across process page tables through `arch_sync_kernel_mappings()` and `pgd_list`.
- Cooperates with kprobes, KFENCE, KMMIO, KVM async page faults, VDSO, and vsyscall emulation.
- Exposes diagnostics used by crash/oops handling and page-table corruption analysis.

## Risks
- High semantic density: subtle interactions between error-code bits, SMAP/PKU/shadow-stack rules, and retry behavior can easily introduce incorrect signals or kernel oopses.
- The x86-32 vmalloc fault path intentionally avoids locks in fragile contexts; regressions here can become non-deterministic crashers.
- `bad_area_access_error()` explicitly documents pkey/VMA races, so user-visible pkey reporting can be stale even when behavior is otherwise correct.
- Stale-TLB handling (`spurious_kernel_fault()`) depends on page-table permission checks matching hardware behavior; mistakes can hide real faults or create warning noise.

## Test/build signals
- Builds under heavy config variation: `CONFIG_X86_32/64`, `CONFIG_X86_PAE`, `CONFIG_EFI`, `CONFIG_VMAP_STACK`, `CONFIG_KFENCE`, `CONFIG_CPU_SUP_AMD`, `CONFIG_X86_F00F_BUG`, `CONFIG_KVM`, `CONFIG_MEMORY_FAILURE`.
- Runtime signals include fault tracepoints, perf page-fault events, unhandled-signal printk output, and explicit `WARN_ON_ONCE()` / `BUG()` sites for invariant violations.
- Useful validation paths are userfault regression tests, vmalloc fault tests on 32-bit, pkey/shadow-stack fault scenarios, and crash-path smoke tests for oops diagnostics.

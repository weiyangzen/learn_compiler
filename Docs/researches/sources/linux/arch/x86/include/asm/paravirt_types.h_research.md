# Research: sources/linux/arch/x86/include/asm/paravirt_types.h

## Purpose
Defines the `pv_ops` table layouts and the macro machinery that turns paravirtual operations into patchable call sites with x86-specific calling-convention handling.

## Important APIs/Data Structures
- `struct pv_cpu_ops`, `struct pv_irq_ops`, `struct pv_mmu_ops`, and `struct paravirt_patch_template` describe the complete paravirtualized surface area that `pv_ops` exports.
- The `PVOP_*`, `PVOP_ALT_*`, and `PARAVIRT_CALL` macros implement the actual calling convention, register clobbers, and alternative-patching behavior for 0-4 argument wrappers.
- `PV_CALLEE_SAVE_REGS_THUNK()` and `PV_CALLEE_SAVE()` generate the special thunks needed when asm callers expect more registers preserved than a normal C call would guarantee.
- Architecture-specific register-clobber sets (`PVOP_CALL_ARGS`, `PVOP_*_CLOBBERS`, `EXTRA_CLOBBERS`) split cleanly between x86_32 and x86_64.

## Control Flow
The header is mostly macro control flow. Wrapper macros expand into inline asm that emits an indirect call placeholder plus alternative metadata; runtime alternatives later patch that site to a direct call or a short instruction sequence, while the thunk macros generate real executable code sections for callee-save adapters.

## Dependencies
- Includes: `<linux/types.h>`, `<asm/paravirt-base.h>`, `<asm/desc_defs.h>`, `<asm/pgtable_types.h>`, `<asm/nospec-branch.h>`.
- Configuration gates visible in this header: `CONFIG_PARAVIRT`, `CONFIG_PARAVIRT_XXL`, `CONFIG_X86_IOPL_IOPERM`, `CONFIG_X86_32`, `CONFIG_X86_64`, `CONFIG_ZERO_CALL_USED_REGS`.
- Externally supplied state or entry points referenced directly: `extern struct paravirt_patch_template pv_ops`, `extern typeof(func) __raw_callee_save_##func; \`.
- Named types declared locally include `struct thread_struct`, `struct mm_struct`, `struct task_struct`, `struct cpumask`, `struct flush_tlb_info`, `struct vm_area_struct`, `struct pv_lazy_ops`, `struct pv_cpu_ops`, ....
- Callable surface visible from this header includes `void`, `void`, `void`, `long`, `void`, `long`, `void`, `void`, `void`, `void`, ....

## Integration Points
- Consumed immediately by `paravirt.h` and `paravirt-spinlock.h`, which wrap these macros in type-safe inline functions.
- Tied to the alternatives framework, ENDBR/CET expectations, retpoline annotations, and the actual hypervisor-provided `pv_ops` table instance.

## Risks
- This is ABI-critical macro code: a wrong constraint, clobber list, or thunk prologue can miscompile every paravirt call site.
- Because alternatives patch these call sites after boot capabilities settle, edits have to preserve both the initial indirect form and the replacement encoding rules.

## Test/Build Signals
- Good coverage includes x86_32, x86_64, CET/IBT-enabled kernels, and `CONFIG_ZERO_CALL_USED_REGS` variants.
- Failures usually present as low-level crashes at patched call sites or impossible register corruption around paravirtual hooks.
- This header contains inline assembly or alternatives machinery, so objtool/assembler coverage matters in addition to C compilation.
- The file is large and macro-dense, so transitive compile coverage from dependent arch/x86 objects is a stronger signal than isolated syntax checks.

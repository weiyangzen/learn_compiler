# Research: sources/linux/arch/x86/include/asm/paravirt.h

## Purpose
Provides the executable x86 paravirtualization interface: a large set of inline wrappers that turn privileged CPU, IRQ, TLB, MMU, and page-table operations into patchable `pv_ops` calls.

## Important APIs/Data Structures
- TLB and MM hooks such as `__flush_tlb_local()`, `native_flush_tlb_multi()`, `paravirt_enter_mmap()`, and the page-encryption notification wrapper abstract guest-specific MMU maintenance.
- Privileged CPU helpers like `read_cr0()`, `write_cr3()`, `paravirt_read_msr()`, descriptor-table loaders, and `load_sp0()` replace direct instruction usage with patch sites.
- Page-table constructors and mutators (`__pte()`, `pte_val()`, `set_pte()`, `set_pgd()`, `ptep_modify_prot_*()`) are all routed through `pv_ops.mmu`, including LA57-aware `set_pgd()` folding logic.
- IRQ and scheduling glue such as `arch_local_irq_disable()`, `arch_start_context_switch()`, and lazy-MMU entry/exit hooks let guests substitute or patch privileged entry operations.

## Control Flow
The header is a web of tiny inline wrappers. Most wrappers funnel into `PVOP_*` or `PVOP_ALT_*` macros so the call site can start as an indirect call and later be patched to a direct call or even an inline instruction sequence. A few wrappers add local branches, such as LA57-aware `set_pgd()` or native/no-op fallbacks when `CONFIG_PARAVIRT` is disabled.

## Dependencies
- Includes: `<asm/paravirt-base.h>`, `<asm/paravirt_types.h>`, `<asm/pgtable_types.h>`, `<asm/asm.h>`, `<asm/nospec-branch.h>`, `<linux/types.h>`, `<linux/cpumask.h>`, `<asm/frame.h>`.
- Configuration gates visible in this header: `CONFIG_PARAVIRT`, `CONFIG_PARAVIRT_XXL`, `CONFIG_X86_IOPL_IOPERM`, `CONFIG_X86_64`, `CONFIG_DEBUG_ENTRY`.
- Callable surface visible from this header includes `native_flush_tlb_local`, `native_flush_tlb_global`, `native_flush_tlb_one_user`, `PVOP_VCALL0`, `PVOP_VCALL0`, `PVOP_VCALL1`, `PVOP_VCALL2`, `PVOP_VCALL1`, `PVOP_VCALL3`, `PVOP_VCALL0`, ....

## Integration Points
- This is the bridge between normal x86 code and hypervisor-specific implementations stored in `pv_ops`.
- It is consumed by low-level entry, page-table, CR/MSR access, TLB maintenance, and scheduler context-switch code throughout arch/x86.

## Risks
- The wrappers encode calling-convention assumptions from `paravirt_types.h`; breaking argument order or return conventions can produce silent low-level corruption.
- Page-table wrappers are especially dangerous because they affect TLB coherence, CR3 switching, PTI shadowing, and guest-visible memory permissions.

## Test/Build Signals
- Build coverage should include native, Xen PV, and generic paravirt XXL variants, ideally on both 32-bit and 64-bit x86.
- Runtime regressions often surface as broken boot under a hypervisor, invalid CR/MSR access paths, or page-table updates that stop flushing correctly.
- The file is large and macro-dense, so transitive compile coverage from dependent arch/x86 objects is a stronger signal than isolated syntax checks.

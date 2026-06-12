# Research: sources/linux/arch/x86/include/asm/pgtable_types.h

## Purpose
Defines the raw x86 page-table bit assignments, cache-mode encodings, and canonical `pgprot` values that all higher-level x86 page-table helpers build upon.

## Important APIs/Data Structures
- The `_PAGE_BIT_*` and `_PAGE_*` macros map hardware and software-managed bits such as present, RW, dirty, PAT, global, NX, pkeys, soft-dirty, uffd-wp, saved-dirty, and PTI-shadow suppression.
- `_COMMON_PAGE_CHG_MASK`, `_PAGE_CHG_MASK`, and `_HPAGE_CHG_MASK` define which bits `pte_modify()`-style helpers preserve versus replace.
- `enum page_cache_mode`, `_PAGE_CACHE_MASK`, `_PAGE_NOCACHE`, and `_PAGE_CACHE_WP` provide the software-to-hardware cache-mode translation contract.
- Canonical `pgprot` values such as `PAGE_NONE`, `PAGE_SHARED`, `PAGE_KERNEL`, `PAGE_KERNEL_ROX`, `PAGE_KERNEL_LARGE`, and their encrypted/non-encrypted forms define the standard protection templates consumed across x86 MM.
- The comments around `_PAGE_SAVED_DIRTY`, `_PAGE_SWP_SOFT_DIRTY`, and shadow stacks document why x86 cannot treat all dirty/write-protect combinations naively.

## Control Flow
Mostly declarative, but configuration options materially change the meaning of some bits: pkey bits disappear when OSPKE is off, NX and SOFTW4 are zero on old 32-bit modes, and soft-dirty/uffd-wp support enable extra software-managed state. The resulting macros drive all later entry-mutation control flow in `pgtable.h`.

## Dependencies
- Includes: `<linux/const.h>`, `<linux/mem_encrypt.h>`, `<asm/page_types.h>`, `<linux/types.h>`, `<asm-generic/pgtable-nop4d.h>`, `<asm-generic/pgtable-nopud.h>`, `<asm-generic/pgtable-nopmd.h>`.
- Configuration gates visible in this header: `CONFIG_X86_64`, `CONFIG_X86_INTEL_MEMORY_PROTECTION_KEYS`, `CONFIG_X86_PAE`, `CONFIG_MEM_SOFT_DIRTY`, `CONFIG_HAVE_ARCH_USERFAULTFD_WP`, `CONFIG_X86_32`, `CONFIG_PGTABLE_LEVELS`, `CONFIG_PROC_FS`.
- Externally supplied state or entry points referenced directly: `extern pteval_t __supported_pte_mask`, `extern pteval_t __default_kernel_pte_mask`, `extern pgprot_t pgprot_writecombine(pgprot_t prot)`, `extern pgprot_t pgprot_writethrough(pgprot_t prot)`, `extern void native_pagetable_init(void)`, `extern void update_page_count(int level, unsigned long pages)`.
- Named types declared locally include `enum page_cache_mode`, `pgprot_t`, `pgd_t`, `p4d_t`, `pud_t`, `pgtable_t`, `struct file`, `enum pg_level`.
- Callable surface visible from this header includes `__pgprot`, `native_pgd_val`, `native_pgd_val`, `native_pgd_val`, `native_p4d_val`, `native_pud_val`, `native_pmd_val`, `cachemode2protval`, `__pgprot`, `__pgprot`, ....

## Integration Points
- This is the bit-level foundation for every x86 PTE/PMD/PUD/PGD helper, plus mem-encryption, PAT/cache-mode handling, swap metadata, and userfaultfd write-protect support.

## Risks
- The meanings here are both hardware ABI and kernel-internal ABI. A changed bit assignment can break CPUs, crash dumps, swap encoding, or software-managed flags all at once.
- The shadow-stack and saved-dirty commentary is operational, not decorative; removing those distinctions would reintroduce invalid or dangerous PTE encodings.

## Test/Build Signals
- Coverage should include pkeys, soft-dirty, uffd-wp, encrypted-memory, 32-bit PAE, and x86-64 builds.
- Runtime failures often manifest as permission anomalies, PAT/cache-mode bugs, or misinterpreted software-managed page bits.
- The file is large and macro-dense, so transitive compile coverage from dependent arch/x86 objects is a stronger signal than isolated syntax checks.

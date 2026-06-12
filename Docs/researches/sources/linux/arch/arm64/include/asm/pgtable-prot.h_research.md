# Research: sources/linux/arch/arm64/include/asm/pgtable-prot.h

## Purpose
This header defines the arm64 software-visible page protection encodings layered on top of the architectural page-table bit layout. It is the place where Linux turns raw PTE/PMD bit assignments into canonical kernel and user protection presets such as `PAGE_KERNEL`, `PAGE_SHARED`, device mappings, stage-2 memory attributes, and PIE/POE-related permission encodings.

## Important APIs/data structures
The core exports are macro definitions rather than structs or functions. Key items include software bits such as `PTE_DIRTY`, `PTE_SPECIAL`, `PTE_PRESENT_INVALID`, and optional `PTE_UFFD_WP`; protection presets such as `PROT_DEFAULT`, `PROT_NORMAL`, `PROT_DEVICE_*`, `_PAGE_*`, and `PAGE_*`; feature-dependent helpers like `lpa2_is_enabled()`, `PTE_MAYBE_NG`, `PTE_MAYBE_SHARED`, `PTE_MAYBE_GP`, `PAGE_S2_MEMATTR(attr)`, and the PIE tables `PIE_E0` and `PIE_E1`. The `pte_pi_index()` macro encodes permission-index inputs from PTE bits.

## Control flow
There is very little runtime control flow here, but several definitions pivot on kernel feature state. `PROT_NS_SHARED` depends on `is_realm_world()`. LPA2 support changes `PTE_MAYBE_SHARED`, `PMD_MAYBE_SHARED`, and `PHYS_MASK_SHIFT`, either through a constant-false macro or a `read_tcr()`-based helper. Stage-2 memory attribute selection checks `cpus_have_final_cap(ARM64_HAS_STAGE2_FWB)`. The PIE encodings are assembled by mapping synthetic page types into PIR register fields, so later code can program hardware permission-indirection state consistently with non-PIE page permissions.

## Dependencies
The header depends on raw page-table definitions from `asm/pgtable-hwdef.h`, address-space constants from `asm/memory.h`, typed wrappers from `asm/pgtable-types.h`, capability queries from `asm/cpufeature.h`, and Realm-state detection from `asm/rsi.h`. It also relies on system-register bit definitions referenced indirectly through helpers like `read_tcr()` and PIE/POR field macros from `asm/sysreg.h`.

## Integration points
`asm/pgtable.h` consumes these macros to implement PTE mutation and access checks. `asm/sparsemem.h` imports `PHYS_MASK_SHIFT` for physical-memory limits. Stage-2/KVM code uses `PAGE_S2_MEMATTR(attr)`. Pointer-auth, BTI, protection-key overlay, and LPA2 support all feed through these definitions, so changes here alter the effective semantics of page protections across the arm64 MM subsystem.

## Risks
This file is configuration-sensitive. A mismatch between software-defined bits and hardware interpretation would corrupt page-table semantics. The `PTE_PRESENT_INVALID` convention is subtle and can be misused by code that assumes `!PTE_VALID` means “fully absent”. LPA2 changes both the shareability encoding and physical-address mask width, so mistakes can silently break systems with wider PA/VA support. The PIE/POE encodings also assume that the selected pseudo-page types stay aligned with PIR/POR programming elsewhere.

## Test/build signals
Signals are mostly compile- and boot-time rather than unit-test based. Build coverage comes from configs enabling `CONFIG_ARM64_LPA2`, `CONFIG_HAVE_ARCH_USERFAULTFD_WP`, BTI, and PIE/POE support. Boot/runtime validation is indirect through page-fault behavior, KVM stage-2 mappings, permission overlay behavior, and any debug VM assertions in later page-table manipulation code. There are no self-tests in this header itself, so regressions usually surface as MM faults, access-permission bugs, or early boot mapping failures.

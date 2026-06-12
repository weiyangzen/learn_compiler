# Research: sources/linux/arch/sh/mm/nommu.c

## Purpose
- Provides the SH NOMMU stubs for TLB/cache update interfaces, explicitly marking MMU-only operations as invalid on NOMMU builds.

## Important APIs/Data Structures
- Important APIs are the `local_flush_tlb_*`, `__flush_tlb_global()`, and `__update_tlb()` stubs.
- Locally defined functions include Copyright, __copy_user, __clear_user, local_flush_tlb_all, local_flush_tlb_mm, local_flush_tlb_range.

## Control Flow
- Most entry points immediately `BUG()` because the generic caller should never invoke MMU-specific TLB manipulation on a NOMMU kernel; only the minimal NOMMU-compatible hooks continue.

## Dependencies
- Includes architecture and kernel interfaces: linux/kernel.h, linux/init.h, linux/string.h, linux/mm.h, asm/cacheflush.h, asm/tlbflush.h, asm/page.h, linux/uaccess.h.
- Depends on generic interfaces that still require symbol definitions even in NOMMU configurations.

## Integration Points
- Prevents accidental linkage gaps while making misuse fail loudly.

## Risks
- If generic code starts depending on one of these paths in NOMMU mode, the failure will be immediate and catastrophic at runtime.

## Test/Build Signals
- File size is 100 lines, which is a rough signal of maintenance complexity and review surface.
- Coverage is mostly configuration/build based: successful NOMMU link plus absence of unexpected TLB-manipulation call sites.

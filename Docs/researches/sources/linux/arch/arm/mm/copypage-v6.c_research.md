# Research: sources/linux/arch/arm/mm/copypage-v6.c

## Purpose
- Implements ARMv6 user-page copy/clear helpers for both aliasing and non-aliasing cache configurations, including a boot-time decision on which strategy to install.

## Important APIs/Data Structures
- Non-aliasing helpers `v6_copy_user_highpage_nonaliasing` and `v6_clear_user_highpage_nonaliasing`.
- Aliasing helpers `v6_copy_user_highpage_aliasing`, `v6_clear_user_highpage_aliasing`, and scratch aliases such as `COPYPAGE_V6_FROM`/`COPYPAGE_V6_TO` from `mm.h`.
- `discard_old_kernel_data`, `v6_userpage_init`, and `struct cpu_user_fns v6_user_fns`.

## Control Flow
- At init time, `v6_userpage_init` inspects cache aliasing characteristics and patches `v6_user_fns` to point at either the aliasing or non-aliasing routines.
- Non-aliasing paths map pages directly, copy/clear them, and clean coherency using the normal kernel mapping.
- Aliasing paths install temporary colored aliases via top-level PTEs, copy through those aliases, flush TLB/cache state, and discard stale kernel data so userspace observes the correct page contents.

## Dependencies
- Uses `asm/cachetype.h`, `asm/cacheflush.h`, `asm/tlbflush.h`, `asm/shmparam.h`, and local `mm.h` alias-slot definitions.
- Relies on highmem, folio/page helpers, and initcall support.

## Integration Points
- Early initcall `v6_userpage_init` finalizes the `cpu_user_fns` backend before normal fault traffic starts.
- The selected helpers serve generic page-copy paths for ARMv6-class CPUs.

## Risks
- The aliasing path manipulates shared scratch mappings; ordering bugs can leak stale translations or clobber another CPU/user of the alias slot.
- If cache-type detection chooses the wrong strategy, the system can suffer silent VIPT alias corruption under normal page faults.

## Test/Build Signals
- Build/runtime behavior depends on ARMv6 cache topology and `v6_userpage_init` running successfully.
- Symptoms of failure include copied executable pages not becoming visible to the icache or data mismatches on copy-on-write faults.

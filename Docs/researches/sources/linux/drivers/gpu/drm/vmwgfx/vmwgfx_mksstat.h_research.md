# Research: sources/linux/drivers/gpu/drm/vmwgfx/vmwgfx_mksstat.h

## Purpose
Defines the optional kernel-side mksGuestStats support used to expose vmwgfx timing counters to the VMware host. When the config option is disabled, it compiles the counter macros away.

## Important APIs/data structures
Key definitions are `MKSSTAT_PID_RESERVED`, `mksstat_kern_stats_t`, `MKS_STAT_TIME_DECL`, `MKS_STAT_TIME_PUSH`, `MKS_STAT_TIME_POP`, and `struct mksstat_timer_t`. Address helpers split a multi-page descriptor into stats, info, and string pages with `vmw_mksstat_get_kern_pstat()`, `vmw_mksstat_get_kern_pinfo()`, and `vmw_mksstat_get_kern_pstrs()`.

## Control flow
When enabled, callers declare a timer, push before a measured region, and pop after it. The macros find or create a per-process kernel stats slot, maintain a top-timer stack marker, and accumulate elapsed nanoseconds in a `MKSGuestStatCounterTime` record.

## Dependencies
Depends on `asm/page.h`, `linux/kconfig.h`, `CONFIG_DRM_VMWGFX_MKSSTATS`, and mksGuestStats descriptor types declared through the broader vmwgfx driver headers.

## Integration points
Included by `vmwgfx_msg.c`, which allocates descriptors and maps their PFNs to the hypervisor. Other vmwgfx paths can wrap expensive regions with the timing macros without carrying host communication details.

## Risks
Counter ordering is ABI-like because enum order determines descriptor layout. The macros depend on `dev_priv` being in scope and on slot acquisition succeeding; failed slot lookup silently prevents accounting for that measured region.

## Test/build signals
Build validation should cover both enabled and disabled `CONFIG_DRM_VMWGFX_MKSSTATS` configurations. Runtime validation is successful mksGuestStats add/reset behavior and monotonic counter increments for wrapped paths.

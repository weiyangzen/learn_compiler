# Research: sources/linux/drivers/video/logo/logo.c

## Purpose
This file selects a boot logo appropriate for a framebuffer color depth. It also supports disabling logos via a module parameter and prevents access after init-only logo data has been freed.

## Important APIs/Data Structures
The main exported API is `fb_find_logo(int depth)`, returning `const struct linux_logo *` or `NULL`. State is controlled by the `nologo` module parameter and the `logos_freed` flag set by `late_initcall_sync(fb_logo_late_init)`.

## Control Flow
At late init, `fb_logo_late_init()` marks logo data as freed. `fb_find_logo()` first rejects requests if `nologo` is true or logos have been freed. It then conditionally selects mono for depth >= 1, VGA16 for depth >= 4, and CLUT224 for depth >= 8, with later matching choices overriding earlier ones. The selected logo symbols are present only when their `CONFIG_LOGO_LINUX_*` options are enabled.

## Dependencies
The file depends on generated `struct linux_logo` symbols from the logo build, `<linux/linux_logo.h>`, module parameters, and initcall ordering. It has an architecture include for m68k setup when applicable.

## Integration Points
Framebuffer console and other early display code call `fb_find_logo()` to obtain an initdata logo before the late init cutoff. The generated logo objects come from `drivers/video/logo/Makefile`.

## Risks
Consumers must not cache and use logo pointers after `logos_freed` becomes true because the assets are marked initdata. The selection policy is depth-only and does not account for display format beyond approximate color capacity.

## Test/Build Signals
Build signals are `EXPORT_SYMBOL_GPL(fb_find_logo)` and conditional references to generated logo symbols. Runtime validation includes `nologo=1` behavior, depth-based selection before late init, and `NULL` return after late init.

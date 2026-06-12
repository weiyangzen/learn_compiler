# Research: sources/linux/drivers/video/fbdev/via/debug.h

## Purpose
`debug.h` provides compile-time debug and warning print macros for the VIA framebuffer driver. It allows verbose messages to be compiled either as `printk()` calls or optimized-away `no_printk()` calls.

## Important APIs/data structures
The public macros are `DEBUG_MSG(f, a...)` and `WARN_MSG(f, a...)`. `VIAFB_DEBUG` defaults to `0` unless pre-defined. `VIAFB_WARN` is defined as `0` in this header. The only included kernel interface is `<linux/printk.h>`.

## Control flow
There is no runtime control flow. Preprocessor conditionals choose `printk()` when the corresponding flag is nonzero and `no_printk()` otherwise.

## Dependencies
The file depends on kernel printk facilities. It is included by `global.h`, so the macros are visible across the VIA fbdev implementation.

## Integration points
Implementation files such as `dvi.c` and `hw.c` use `DEBUG_MSG()` for chip identification and mode-setting traces. `WARN_MSG()` is available for warning-style messages but is disabled by default.

## Risks
Because `VIAFB_WARN` is unconditionally defined to `0`, external attempts to enable it before inclusion would be overwritten. Debug messages compiled as `no_printk()` still provide format checking but do not emit runtime output, which can make hardware bring-up opaque unless the macro is changed.

## Test/build signals
Build signals are successful format checking for debug call sites. Runtime signals only appear if `VIAFB_DEBUG` or `VIAFB_WARN` are enabled, at which point DVI/hardware initialization should emit diagnostic `printk()` lines.

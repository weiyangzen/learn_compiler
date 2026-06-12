# Research: sources/linux/drivers/usb/musb/Makefile

## Purpose
This Makefile maps MUSB Kconfig symbols to object files. It builds the shared `musb_hdrc` module or built-in object from core, tracing, optional role, optional debugfs, platform glue, and DMA backend components.

## Important APIs and Data Structures
`musb_hdrc-y` always includes `musb_core.o` and `musb_trace.o`. Role selections add `musb_virthub.o`, `musb_host.o`, `musb_gadget_ep0.o`, and `musb_gadget.o`. `CONFIG_DEBUG_FS` adds `musb_debugfs.o`. Platform objects include `da8xx.o`, `jz4740.o`, `mediatek.o`, `mpfs.o`, and `musb_dsps.o` when their symbols are enabled. DMA backend objects include `musbhsdma.o`, `tusb6010_omap.o`, `ux500_dma.o`, and `musb_cppi41.o`.

## Control Flow
The build first creates `musb_hdrc` for `CONFIG_USB_MUSB_HDRC`, then appends role-specific objects based on concatenated host/dual-role and gadget/dual-role symbols. Platform glue drivers are built as separate objects selected by their own symbols. DMA objects are appended into `musb_hdrc`, making the DMA backend part of the common core module.

## Dependencies
The file depends on Kconfig resolving symbols such as `USB_MUSB_HDRC`, `USB_MUSB_HOST`, `USB_MUSB_DUAL_ROLE`, platform glue symbols, `CONFIG_DEBUG_FS`, and DMA symbols. It also sets `CFLAGS_musb_trace.o` so trace generation can find the local trace header.

## Integration Points
This file is the build integration point between `Kconfig` and the C sources. It ensures the core exports in `musb_core.c` are compiled with the host/gadget/DMA implementations that call them and that platform glue modules can register child `musb-hdrc` devices.

## Risks
If Kconfig permits incompatible DMA choices, this Makefile can compile multiple DMA engines into the common object even though the comments expect a single active scheme. Missing `CFLAGS_musb_trace.o` would break trace header generation. Role concatenation depends on Kbuild's handling of `y`/`m` symbol text.

## Test and Build Signals
Build signals include correct object lists for each `.config`, successful trace compilation with the local include path, and module names matching Kconfig help text such as `musb-hdrc`, `mpfs`, or glue-specific objects.

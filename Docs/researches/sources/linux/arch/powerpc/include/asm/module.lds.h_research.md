# Research: sources/linux/arch/powerpc/include/asm/module.lds.h

## Purpose
Provides the PowerPC linker-script fragment that forces alignment of the module `.toc` section. It is extremely small but matters for ABI-correct access to TOC/GOT data.

## Important APIs/Data Structures
The only effective API is the linker-script `SECTIONS` fragment that creates `.toc 0 : ALIGN(256) { *(.got .toc) }`.

## Control Flow
There is no runtime control flow. The effect happens at link time when module linker scripts include this fragment and the linker places `.got` and `.toc` contents at the required alignment.

## Dependencies
Dependencies are the module link stage and any ABI assumptions that require 256-byte TOC alignment. It is consumed by build infrastructure rather than C code.

## Integration Points
Integration points are PowerPC module linker scripts and the runtime module loader, which rely on the resulting layout being ABI-compatible.

## Risks
Risk is concentrated but important: if TOC alignment changes or this fragment is omitted, modules may still link but later compute incorrect TOC-relative addresses.

## Test/Build Signals
Build signals are enough here: inspect linked module sections and confirm `.toc` placement. Runtime validation is indirect via successful module execution on TOC-sensitive ppc64 code paths.

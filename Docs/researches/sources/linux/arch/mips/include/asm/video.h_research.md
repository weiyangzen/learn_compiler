# Research: sources/linux/arch/mips/include/asm/video.h

## Purpose
Supplies the MIPS framebuffer/video arch hooks that generic video code expects, including framebuffer page protections and 64-bit access helpers. It is a thin adapter over `asm-generic/video.h`.

## Important APIs/Data Structures
Prominent macros/constants: `pgprot_framebuffer`, `fb_readq`, `fb_writeq`.

## Control Flow
Macro-only compile-time behavior.

## Dependencies
Direct dependencies: `asm/page.h`, `asm-generic/video.h`. These includes show whether the header is binding to generic kernel helpers, other MIPS arch contracts, or exported uapi definitions.

## Integration Points
Used by framebuffer and video drivers that include the arch video header.

## Risks
Low-to-moderate; page-protection or read/write helper mismatches can degrade framebuffer correctness or performance.

## Test/Build Signals
Build behavior depends on `CONFIG_64BIT`. The file is mostly compile-time metadata or macro glue, so validation comes more from successful inclusion and downstream use than from direct unit-style execution.

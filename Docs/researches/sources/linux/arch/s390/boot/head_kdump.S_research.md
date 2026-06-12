# Research: sources/linux/arch/s390/boot/head_kdump.S

## Purpose
This assembly fragment implements the early kdump entry path for s390. It relocates the crash kernel image when necessary and then restarts execution at the relocated startup address.

## Important APIs/Data Structures
Its main symbol is startup_kdump, with startup_kdump_relocated as the relocated continuation in crash-dump builds. Important fixed addresses are DATAMOVER_ADDR and COPY_PAGE_ADDR, which host the temporary mover code and copy buffer during relocation.

## Control Flow
When CONFIG_CRASH_DUMP is enabled, startup_kdump switches to 64-bit mode, checks whether the image is already relocated, copies a small data-mover routine first to low memory and then into the reserved crash region, swaps old and new pages to relocate the kernel, and finally lpswe jumps into startup. Without crash-dump support, the symbol resolves to a deliberate crash loop PSW instead.

## Dependencies
It depends on SIGP architecture switching, the startup symbol from the main head path, and on crash-kernel metadata stored in the image. Because it is textually included from head.S, symbol and offset assumptions must match that parent file.

## Integration Points
head.S includes this file directly so the kdump entry logic becomes part of the primary boot assembly. The crash kernel parameters that describe base and size are consumed from the image layout established elsewhere.

## Risks
This path is position-independent but still extremely address-sensitive. If the copied mover overlaps unexpected memory or if the crash-kernel metadata is wrong, relocation can destroy either the old memory image or the new kernel before diagnostics exist.

## Test/Build Signals
Validation is mostly configuration and runtime based: CONFIG_CRASH_DUMP determines whether the real mover is built, and successful crash-kernel boot is the main behavioral signal. Link-time symbol resolution against startup is the immediate build signal.

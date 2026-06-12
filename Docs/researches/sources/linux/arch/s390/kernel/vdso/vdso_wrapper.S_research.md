# Research: sources/linux/arch/s390/kernel/vdso/vdso_wrapper.S

## Purpose
- Embeds the fully linked `vdso.so` binary into a page-aligned kernel object so the kernel can map the exact ELF image into user processes.

## Important APIs and Data Structures
- Defines global symbols `vdso_start` and `vdso_end`.
- Uses `.incbin "arch/s390/kernel/vdso/vdso.so"` to include the built shared object verbatim.

## Control Flow
- No runtime logic; this is link-time data inclusion with page alignment before and after the embedded binary.

## Dependencies
- The vDSO Makefile must build `vdso.so` before this object is assembled.

## Integration Points
- `vdso.c` uses `vdso_start`/`vdso_end` to build page lists, size calculations, and alternative-instruction patching over the embedded ELF.

## Risks
- Stale dependency ordering would embed an outdated or missing `vdso.so`.
- Page alignment matters because the kernel maps the binary by page.

## Test/Build Signals
- Build success and correct `vdso_start`/`vdso_end` symbol sizes are the main signals.

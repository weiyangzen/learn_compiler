# Research: sources/linux/arch/arm/kernel/relocate_kernel.S

## Purpose
This file contains the self-contained relocation stub used by ARM kexec to copy the new kernel image into place and then jump into it.

## Important APIs/data structures
- `relocate_new_kernel`: main relocation entry point.
- `relocate_new_kernel_size`: exposes the stub size for copying with `fncpy()`.
- Implicit offsets from `<asm/kexec.h>`: `KEXEC_INDIR_PAGE`, `KEXEC_START_ADDR`, `KEXEC_MACH_TYPE`, `KEXEC_R2`.

## Control flow
The stub loads its metadata from a trailer placed after the function body. If there is no indirection page, it skips copying and jumps directly to the target kernel entry. Otherwise it walks kexec indirection entries, switching among destination pages, nested indirection pages, end markers, and source pages. Source pages are copied word-by-word in 4 KiB units to the current destination page. After relocation, it jumps to the new kernel entry with `r0=0`, `r1=mach_type`, and `r2` restored from saved boot arguments.

## Dependencies
- Kexec metadata layout from `<asm/kexec.h>`.
- ARM/Thumb return macros from `<asm/assembler.h>`.

## Integration points
- Used by ARM kexec and crashdump transitions.
- Designed to be copied to a safe execution buffer before use.

## Risks
- The stub must be position-independent and self-sufficient; any accidental external dependency would break kexec.
- Incorrect parsing of indirection/source markers would corrupt the new kernel image.

## Test/build signals
- Runtime validation is successful kexec/crashdump boot on ARM.
- The explicit alignment and exported size symbol are clues that tooling copies this blob and therefore depends on exact layout.

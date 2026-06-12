# Research: sources/linux/arch/arm/boot/Makefile

## Purpose
This Makefile builds ARM boot artifacts from `vmlinux`, including raw `Image`, compressed `zImage`, optional `xipImage`, `uImage`, and `bootpImage`. It also derives key physical load addresses used by downstream boot formats.

## Important APIs/data structures
- `OBJCOPYFLAGS := -O binary -R .comment -S` defines binary image extraction behavior.
- `ZRELADDR` is derived from `CONFIG_PHYS_OFFSET` plus `TEXT_OFFSET` when possible.
- Key targets are `Image`, `zImage`, `xipImage`, `uImage`, and `bootpImage`.
- The `subdir- := bootp compressed dts` line defines the subordinate build areas used by the boot flow.

## Control flow
- For normal kernels, `Image` is objcopied from `vmlinux`, `compressed/vmlinux` is built from `Image`, and `zImage` is then objcopied from that compressed ELF.
- For XIP kernels, `xipImage` is the only valid artifact; attempts to build `Image` or `zImage` are rejected explicitly.
- `uImage` wraps `zImage` after validating that exactly one load address is available.
- `bootpImage` delegates to the `bootp` subdirectory, which appends an initrd/header blob around `zImage`.

## Dependencies
- Consumes `TEXT_OFFSET`, `CONFIG_PHYS_OFFSET`, `CONFIG_XIP_KERNEL`, `CONFIG_ZBOOT_ROM`, and `LOADADDR`.
- Relies on `arch/arm/boot/compressed/Makefile` and `arch/arm/boot/bootp/Makefile` for subordinate artifact construction.

## Integration points
- This file is the top of the ARM boot-artifact pipeline and is called by `arch/arm/Makefile`.
- It exports `ZRELADDR`, `PARAMS_PHYS`, and `PHYS_OFFSET` to child Makefiles.

## Risks
- Wrong physical offset or load-address assumptions propagate directly into broken boot images.
- The explicit XIP/non-XIP split prevents invalid image combinations, but also means config mismatches fail late at artifact creation time.

## Test/build signals
- Successful generation of the requested boot artifact is the main signal.
- The Makefile emits clear failures for unsupported artifact/config combinations and ambiguous `uImage` load addresses.

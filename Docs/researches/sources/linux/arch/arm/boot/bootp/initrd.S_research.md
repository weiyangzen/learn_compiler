# Research: sources/linux/arch/arm/boot/bootp/initrd.S

## Purpose
This file embeds the external initrd binary into the `bootp` image and exposes start/end labels for the assembly header and linker.

## Important APIs/data structures
- `initrd_start` and `initrd_end` are global symbols bracketing the embedded payload.
- `.incbin INITRD` performs the actual binary inclusion.

## Control flow
- There is no executable control flow; the file contributes a data blob and symbol boundaries.

## Dependencies
- Depends on `AFLAGS_initrd.o` supplying the `INITRD` filename from the Makefile.

## Integration points
- `init.S` uses `initrd_start` and the computed size to relocate the payload at boot.

## Risks
- If the provided initrd path is wrong or stale, the build may succeed or fail depending on file existence, but the embedded payload will not match user expectations.

## Test/build signals
- Build-time success means the external initrd file was found and included.
- Runtime validation is the kernel seeing the expected initrd after boot.

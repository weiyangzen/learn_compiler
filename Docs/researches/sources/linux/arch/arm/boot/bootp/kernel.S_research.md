# Research: sources/linux/arch/arm/boot/bootp/kernel.S

## Purpose
This file embeds `arch/arm/boot/zImage` into the `bootp` wrapper and publishes symbol boundaries used for jumping into the kernel payload.

## Important APIs/data structures
- `kernel_start` and `kernel_end` are the key symbols.
- `.incbin "arch/arm/boot/zImage"` pulls the compressed ARM kernel image directly into the output.

## Control flow
- The file itself has no logic beyond exposing the entry label where `init.S` branches after ATAG fixups.

## Dependencies
- Depends on `arch/arm/boot/zImage` already existing.

## Integration points
- `init.S` transfers control to `kernel_start` after relocating the initrd and updating boot parameters.

## Risks
- Stale or mismatched `zImage` content would directly affect the wrapper output because the payload is embedded verbatim.

## Test/build signals
- The `bootp` link depends on this object and therefore on the existence of `zImage`.

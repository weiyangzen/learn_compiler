# Research: sources/linux/arch/arm64/kernel/vdso32-wrap.S

## Purpose
- Embeds the built compat 32-bit vDSO shared object into the kernel image.

## Important APIs/Data Structures
- `vdso32_start` and `vdso32_end` bracket the `arch/arm64/kernel/vdso32/vdso.so` binary blob.

## Control Flow
- No runtime logic; contributes aligned read-only binary data to the kernel image.

## Dependencies
- Depends on the compat vDSO sub-build producing `vdso.so`.

## Integration Points
- `vdso.c` uses these symbols to initialize the AArch32 vDSO page list when `CONFIG_COMPAT_VDSO` is enabled.

## Risks
- Build artifact mismatch or malformed compat vDSO propagates to runtime ELF validation.

## Test/Build Signals
- Page-aligned `incbin` layout mirrors the 64-bit wrapper, which is a strong consistency signal across the two ABIs.

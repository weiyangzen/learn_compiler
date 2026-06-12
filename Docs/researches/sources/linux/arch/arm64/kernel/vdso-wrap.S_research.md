# Research: sources/linux/arch/arm64/kernel/vdso-wrap.S

## Purpose
- Embeds the built 64-bit vDSO shared object into the kernel image as page-aligned binary data.
- Publishes linker-visible bounds used later by vDSO initialization code.

## Important APIs/Data Structures
- `vdso_start` and `vdso_end` are global symbols surrounding the `.incbin` payload.
- The payload is `arch/arm64/kernel/vdso/vdso.so`.

## Control Flow
- No runtime logic; the file contributes a page-aligned `.rodata` blob to the final kernel image.

## Dependencies
- Depends on the vDSO build producing `vdso.so` before final kernel link.
- Uses assembler/linker page-alignment macros and the `emit_aarch64_feature_1_and` note macro.

## Integration Points
- `vdso.c` reads `vdso_start`/`vdso_end` to validate the ELF image and construct the page list mapped into userspace.
- The build system and linker script must preserve page alignment because userspace mappings use page granularity.

## Risks
- Missing or malformed `vdso.so` turns into a runtime ELF validation failure in `vdso.c`.
- Binary inclusion means ABI changes are produced by the vDSO sub-build, not by this wrapper itself.

## Test/Build Signals
- The `incbin` path is a direct build-time dependency edge.
- Presence of explicit page alignment before and after the blob shows mapping assumptions are strict.

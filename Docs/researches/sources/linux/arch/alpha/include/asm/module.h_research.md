# Research: sources/linux/arch/alpha/include/asm/module.h

## Purpose
This header adds Alpha-specific module metadata for relocation handling and ensures a GOT section exists for loadable modules.

## Important APIs/data structures
- `struct mod_arch_specific { unsigned int gotsecindex; }`: per-module architecture extension storing the GOT section index.
- `ARCH_SHF_SMALL` mapped to `SHF_ALPHA_GPREL`.
- Under `MODULE`, inline assembly emits an empty `.got` section aligned to 8 bytes.

## Control flow
No runtime logic. The effect is at module build/link time: Alpha module code can rely on a GOT section being present and can store architecture-specific relocation metadata.

## Dependencies
- `asm-generic/module.h` and Alpha ELF section-flag definitions.

## Integration points
- Consumed by Alpha module loader/linker code handling GP-relative relocations.

## Risks
- GOT section/index handling must remain aligned with Alpha relocation semantics or module loading will fail.

## Test/build signals
- Validation is by successful module builds/loads on Alpha and correct processing of GP-relative relocations.

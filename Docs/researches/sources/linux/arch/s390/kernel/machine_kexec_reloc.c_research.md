# Research: sources/linux/arch/s390/kernel/machine_kexec_reloc.c

## Purpose
Provides the low-level relocation writer used when applying ELF relocations to s390 kexec purgatory code.

## Important APIs/Data Structures
- `arch_kexec_do_relocs(int r_type, void *loc, unsigned long val, unsigned long addr)`: single exported helper that writes one relocation according to s390 ELF relocation semantics.

## Control Flow
- The function switches on `r_type` and directly updates the target location for supported absolute, PC-relative, and `R_390_RELATIVE` relocation types.
- Some encodings preserve non-relocation bits in the target word, such as 12-bit and 20-bit instruction-immediate fields.
- Unknown relocation types return `1`, signaling the caller to reject the image.

## Dependencies
- Depends on `linux/elf.h` and `asm/kexec.h` for relocation constants and exported declaration.

## Integration Points
- `machine_kexec_file.c` calls this helper from `arch_kexec_apply_relocations_add()` while fixing up purgatory sections.
- The relocation semantics must match the ones used by module relocation and by the toolchain that built purgatory.

## Risks
- Relocation writing is intentionally low-level and unchecked beyond type matching; wrong field encoding logic would create subtly invalid purgatory code.
- The function trusts that callers only pass supported widths and properly range-checked values.

## Test/Build Signals
- Integration is exercised whenever `kexec_file_load` prepares purgatory on s390.
- No standalone tests are present; failure usually shows up as a purgatory boot failure after an apparently successful load.

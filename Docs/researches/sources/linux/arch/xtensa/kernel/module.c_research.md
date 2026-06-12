# Research: sources/linux/arch/xtensa/kernel/module.c

## Purpose
- Implements Xtensa module-loader relocation handling for ELF32 modules, including arch-specific decoding of PC-relative instruction slots.

## Important APIs/Data Structures
- `apply_relocate_add()` and internal opcode decoders `decode_calln_opcode()` and `decode_l32r_opcode()`.

## Control Flow
- `apply_relocate_add()` walks each `Elf32_Rela`, finds the relocation site and symbol value, and then handles simple absolute relocations or decodes slot-0 instruction operands for `CALLN` and `L32R` fixups.
- Range checks reject out-of-range PC-relative relocations, while unsupported FLIX or ALT relocation classes fail the module load with `-ENOEXEC`.

## Dependencies
- Depends on generic module-loader ELF types, Xtensa instruction encoding knowledge, and endianness-specific byte layouts.

## Integration Points
- Called by the generic module loader whenever an Xtensa module with RELA relocations is loaded.

## Risks
- Module relocation bugs manifest as immediate code corruption in loaded modules. The instruction-decode paths are especially sensitive because they patch bitfields rather than writing plain words.

## Test/Build Signals
- Build signal is successful module-loader linkage under `CONFIG_MODULES`.
- Runtime signals are loadable Xtensa modules, correct relocation of call and literal-load sites, and clear rejection of unsupported relocation classes.

# Research: sources/linux/scripts/gen-btf.sh

## Purpose
`gen-btf.sh` generates BTF data for a target ELF file. It handles both vmlinux output, where detached BTF objects are produced for final linking, and module output, where BTF sections are embedded back into the module.

## Important APIs/Data Structures
The script accepts `--btf_base <file>` and one ELF file. Key shell functions are `usage()`, `is_enabled()`, `gen_btf_data()`, `gen_btf_o()`, `embed_btf_data()`, and `cleanup()`. It uses intermediate files such as `${ELF_FILE}.BTF.1`, `${ELF_FILE}.BTF`, `${ELF_FILE}.btf.o`, `${ELF_FILE}.BTF.base`, and `${ELF_FILE}.BTF_ids`.

## Control Flow
Argument parsing determines whether the mode is `vmlinux` or `module`. `gen_btf_data()` runs `pahole` to encode detached BTF, then `resolve_btfids` to transform BTF and produce ID data. In vmlinux mode, `gen_btf_o()` creates a relocatable object containing `.BTF`. In module mode, `embed_btf_data()` adds `.BTF`, optional `.BTF.base`, and patches `.BTF_ids`. A trap removes temporary files on exit.

## Dependencies
The script depends on environment variables and tools including `PAHOLE`, `PAHOLE_FLAGS`, `RESOLVE_BTFIDS`, `RESOLVE_BTFIDS_FLAGS`, `CC`, `CLANG_FLAGS`, `KBUILD_CPPFLAGS`, `KBUILD_CFLAGS`, `OBJCOPY`, `KBUILD_VERBOSE`, and `objtree`.

## Integration Points
It is consumed by kernel build/link flows for vmlinux and modules, especially `scripts/link-vmlinux.sh` for vmlinux BTF artifacts. Module callers pass vmlinux as `--btf_base`.

## Risks
Tool versions and endian handling matter. `gen_btf_o()` patches ELF `e_type` bytes directly, so incorrect endianness detection or unexpected ELF layout would break linking. Cleanup removes temporary files, so failures need captured logs for diagnosis.

## Test/Build Signals
Build validation should confirm vmlinux mode produces `${ELF_FILE}.btf.o` and `${ELF_FILE}.BTF_ids`, while module mode embeds `.BTF` and patches IDs. Verbose builds with `KBUILD_VERBOSE=1` show the invoked toolchain commands.

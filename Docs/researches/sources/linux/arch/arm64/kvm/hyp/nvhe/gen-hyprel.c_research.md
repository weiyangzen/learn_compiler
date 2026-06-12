# Research: sources/linux/arch/arm64/kvm/hyp/nvhe/gen-hyprel.c

## Purpose
This is a build-time host tool that scans the relocatable ELF containing `.hyp*` sections and emits assembly describing absolute-address relocations that the kernel must fix up when converting kernel virtual addresses into hyp virtual addresses.

## Important APIs/data structures
- The global `elf` struct caches the mapped ELF image, section table, and section-string table.
- `init_elf()` validates that the input is a relocatable AArch64 ELF with the expected endianness.
- `emit_rela_section()` walks relocation sections and filters them down to hyp sections only.
- `emit_rela_abs64()` emits `.word` storage plus `.reloc ... R_AARCH64_PREL32` directives that let the final `vmlinux` link encode patch points.
- `main()` is a straight-line driver: validate arguments, map ELF, emit prologue, emit relocations, emit epilogue.

## Control flow
- The program mmaps the entire ELF, checks magic, class, machine, and endian fields, then derives section metadata directly from headers.
- It iterates every section; `SHT_RELA` sections are parsed while `SHT_REL` is rejected outright.
- For each relocation entry in a `.hyp*` target section, it accepts known PC-relative/control-flow forms and emits output only for `R_AARCH64_ABS64`.
- Unexpected relocation kinds terminate the program with `fatal_error()`, making the tool a policy gate for acceptable hyp code generation.

## Dependencies
- Depends on standard ELF and POSIX APIs: `open`, `fstat`, `mmap`, and `<elf.h>`.
- Uses generated kernel configuration for endian selection through `generated/autoconf.h`.
- Integrates with the hyp linker script via the `__hyp_section_*` symbol naming contract and `.hyp.reloc` section name.

## Integration points
- This tool feeds the kernel build rather than runtime code; its stdout becomes an assembly source consumed by the final link.
- The emitted relocation table is later interpreted by kernel-side hyp relocation logic so that statically linked nVHE code can run under a different VA mapping than the kernel.
- The accepted relocation whitelist constrains how the compiler and linker may encode references in hyp code.

## Risks
- Any new relocation kind produced by toolchain upgrades or new compiler features will hard-fail the build until explicitly allowed here.
- The code assumes section naming has already been normalized to `.hyp...`; if earlier link stages change that convention, the tool silently stops emitting relevant entries.
- The PREL32 output format assumes downstream runtime relocation logic matches the exact layout and symbol naming scheme.

## Test/build signals
- Build failure is the primary signal: `fatal_error()` aborts on malformed ELF, wrong architecture, unexpected `SHT_REL`, or unknown relocation types.
- The relocation whitelist explicitly mentions kCFI (`R_AARCH64_ABS32`) and numerous PC-relative forms, which is a strong indicator that this tool is maintained alongside toolchain feature drift.

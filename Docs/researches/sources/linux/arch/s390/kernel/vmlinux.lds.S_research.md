# Research: sources/linux/arch/s390/kernel/vmlinux.lds.S

## Purpose
- Main linker script for the s390 kernel image, defining segment layout, special runtime patch tables, AMODE31 placement, low-level boot metadata sections, and sanity assertions on relocation-related sections.

## Important APIs and Data Structures
- Organizes `.text`, rodata, `.data..ro_after_init`, `.skey_region_table`, GOT/data, init sections, alternative tables, stack-protector patch table, nospec patch tables, AMODE31 sections, percpu, BSS, and `.vmlinux.info`.
- Exposes many linker symbols consumed by boot/runtime code: `_stext`, `_etext`, `_edata`, `__init_begin/end`, `__stack_prot_start/end`, `__skey_region_start/end`, `_start_amode31_refs`, `_samode31`, `_eamode31`, and others.
- `PHDRS` sets separate text/data PT_LOAD segments plus PT_NOTE.

## Control Flow
- Pure link-time orchestration: lays out the kernel image at `TEXT_OFFSET`, reserves runtime-discard or boot-preserved areas, and emits INFO records used by the decompressor.
- Assertions enforce that `.got.plt`, `.plt`, and `.rela.*` remain empty or limited to reserved entries, preventing unexpected runtime relocations.

## Dependencies
- Generic linker-script helpers, s390-specific section macros, and many architecture features that register patch/metadata entries into named sections.

## Integration Points
- `setup.c`, `stackprotector.c`, `skey.c`, decompressor code, AMODE31 helpers, alternative-instruction patching, and no-spec mitigation setup all depend on symbols or section ranges defined here.

## Risks
- Linker-script regressions can break boot, relocations, patch tables, crash analysis, or runtime assumptions long before a C-level error is visible.
- The script intentionally forbids unexpected PLT/relocation artifacts; toolchain changes may trigger assertions.

## Test/Build Signals
- Build/link success and assertion satisfaction are the main signals.
- Boot success further validates that exported section boundaries match runtime consumers’ expectations.

# Research: sources/linux/arch/x86/kernel/vmlinux.lds.S

## Purpose
This file is the x86 kernel linker script, defining the final image layout, section ordering, load addresses, exported linker symbols, and many architecture-specific alignment and safety assertions.

## Important APIs/data structures
- Entry symbols: `ENTRY(phys_startup_32)` / `ENTRY(phys_startup_64)`.
- Section layout macros such as `X86_ALIGN_RODATA_BEGIN/END`, `BSS_DECRYPTED`, and `KEXEC_RELOCATE_KERNEL`.
- Output sections for `.text`, rodata, `.data`, `ORC_UNWIND_TABLE`, init sections, alternatives/retpoline metadata, percpu, `.bss`, `.brk`, debug sections, and discard/assert-only sections.
- Exported linker symbols like `_text`, `_etext`, `_sdata`, `_edata`, `__bss_start`, `__bss_stop`, `__init_begin`, `__init_end`, `__end_of_kernel_reserve`, `_end`, and many architecture helper boundaries.

## Control flow
- The preprocessor selects 32-bit or 64-bit output architecture and entry point, then expands generic and x86-specific section macros.
- The main `SECTIONS` block lays out text first, then rodata, data, bug/ORC tables, init code/data, alternative patching metadata, percpu data, BSS, reserve boundaries, and the brk/scratch tail regions.
- After section layout, a series of `ASSERT()`s verifies kernel image size, thunk/cacheline placement, SRSO aliasing properties, GOT/PLT emptiness, and absence of runtime relocations.
- The script ends by computing ELF note constants and including startup exports.

## Dependencies
- Generic linker script fragments from `asm-generic/vmlinux.lds.h` plus x86-specific headers for offsets, page types, ORC lookup layout, cache sizing, boot constants, and kexec limits.
- Many named input sections are produced by architecture code elsewhere, including ORC unwind data, retpoline metadata, alternative instruction tables, and mitigation-specific sections.

## Integration points
- `unwind_orc.c` depends on `ORC_UNWIND_TABLE` placement and the ORC lookup symbols this script emits.
- Boot code depends on startup entry symbol selection and on numerous linker-defined boundaries for init, BSS, brk, and reserved kernel memory.
- Security mitigations such as retpoline, IBT, SRSO, ITS, SME, and kexec relocation each reserve dedicated sections or assertions here.
- Crash/debug tooling consumes many exported symbols and final layout invariants defined by this script.

## Risks
- This script is a high-blast-radius file: small layout mistakes can break boot, memory permissions, alternatives patching, ORC unwinding, mitigations, or runtime relocation assumptions.
- Many conditions are config-dependent, so correctness relies on the combinatorial interaction of preprocessor guards and generic linker macros.
- The numerous assertions show that x86 relies on precise alignment and symbol relationships, not just rough section ordering.

## Test/build signals
- Build-time assertions are the primary safety net; many failures will surface as linker errors rather than runtime bugs.
- Presence of dedicated sections like ORC tables, retpoline sites, and decrypted BSS are visible in built images and symbol maps.
- Non-`CONFIG_COMPILE_TEST` builds enforce `KERNEL_IMAGE_SIZE` limits explicitly.

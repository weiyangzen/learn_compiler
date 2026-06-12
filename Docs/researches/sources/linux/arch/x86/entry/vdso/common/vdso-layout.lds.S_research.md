# Research: sources/linux/arch/x86/entry/vdso/common/vdso-layout.lds.S

## Purpose
Defines the shared linker-script layout for x86 vDSO images. It places the vvar symbols, ELF metadata, text, alternatives, and exception table into a single read-only PT_LOAD layout suitable for user mapping.

## Important APIs/Data Structures
Key script symbols are `VDSO_VVAR_SYMS`, `vclock_pages`, `pvclock_page`, `hvclock_page`, and the collected sections `.dynamic`, `.rodata`, `.note*`, `.eh_frame*`, `.text`, `.altinstructions`, `.altinstr_replacement`, and `__ex_table`. It also explicitly defines PHDRs like `text`, `dynamic`, `note`, `eh_frame_hdr`, `gnu_stack`, and `gnu_property`.

## Control Flow
The script places vvar-related symbols before the ELF headers, then emits dynamic/link metadata, read-only data, notes, unwind info, executable text, alternative instruction tables, and exception-table content. Finally it discards unwanted sections such as `.discard*` and `__bug_table`, and declares the exact program headers so the output has one RX PT_LOAD segment and separate note/dynamic headers.

## Dependencies
Depends on `asm/vdso.h`, `asm/vdso/vsyscall.h`, and `vdso/datapage.h` macros that define page layout and shared-data symbols. ABI-specific version scripts like `vdso32.lds.S`, `vdso64.lds.S`, and `vdsox32.lds.S` include this file and then append exported-symbol policies.

## Integration Points
This script is the shared physical layout contract for all x86 vDSO images. Runtime mapping code in `vma.c` and user-space loaders both depend on the resulting layout, especially the proximity of vvar/vclock pages and the presence of PT_NOTE/PT_GNU_PROPERTY metadata.

## Risks
Linker-script bugs can make the vDSO unmappable, writable, incorrectly aligned, or inconsistent with the kernel’s vvar page assumptions. The explicit PHDR layout is especially sensitive because user loaders and kernel mapping code both rely on it being a compact single-load shared object.

## Test/Build Signals
Build signals are successful linking of each vDSO `.so.dbg` and correct section/program-header layout under tools like `readelf`. Runtime signals are successful user mapping of vDSO and vvar pages, valid symbol resolution, and working exception fixups or alternatives in the final image.

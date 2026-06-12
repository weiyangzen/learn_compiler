# Research: sources/linux/arch/powerpc/include/asm/module.h

## Purpose
Defines PowerPC module-loader architecture metadata, including PLT/stub/GOT/TOC bookkeeping and optional dynamic-ftrace trampoline state. It also emits empty section declarations so module code has architecture-specific areas available for later fixups.

## Important APIs/Data Structures
Important structures are `struct ppc_plt_entry` on 32-bit and `struct mod_arch_specific` on all builds. Key APIs are `module_trampoline_target()` and `module_finalize_ftrace()` when dynamic ftrace is enabled, plus the embedded `asm()` section declarations for `.stubs`, `.mygot`, `.plt`, and `.init.plt`.

## Control Flow
Control flow is mostly at module-load/link-fixup time. The loader fills `mod_arch_specific`, expands stub/TOC/GOT sections as needed, and optional ftrace setup resolves trampoline targets and finalizes architecture-specific patching.

## Dependencies
Dependencies include generic module infrastructure, PowerPC bug definitions, ELF section knowledge, ABI configuration (`__powerpc64__`, `CONFIG_PPC_KERNEL_PCREL`, `CONFIG_PPC64_ELF_ABI_V1`), and optional dynamic-ftrace support.

## Integration Points
Integration points are the PowerPC module loader, relocation/fixup code, and ftrace. The section declarations also influence how module object files are laid out before the runtime loader edits them.

## Risks
Risk is medium to high because module relocation failures are architecture- and ABI-sensitive. Wrong stub/GOT/TOC bookkeeping can break far branches or function-descriptor handling in ways that only surface for certain module sizes or placement.

## Test/Build Signals
Build signals should include 32-bit and 64-bit module-enabled builds, PC-relative and TOC-based variants, and dynamic-ftrace on/off. Runtime validation should include loading modules with far relocations and confirming ftrace trampoline patching works.

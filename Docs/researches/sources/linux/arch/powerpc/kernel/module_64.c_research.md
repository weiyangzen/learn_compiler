# Research: sources/linux/arch/powerpc/kernel/module_64.c

## Purpose
Implements the PPC64 module loader backend, including ELF ABI checks, stub and GOT sizing, relocation application, TOC or PC-relative address handling, function-descriptor support, and ftrace trampoline provisioning.

## Important APIs/Data Structures
Important entry points are `module_elf_check_arch`, `module_frob_arch_sections`, `apply_relocate_add`, `module_trampoline_target`, and `module_finalize_ftrace`. Key structures are `struct ppc64_stub_entry` for far-call trampolines and `struct ppc64_got_entry` for PC-relative GOT slots. Helper logic covers ELFv1 function descriptors, ELFv2 local entry offsets, `.TOC.` symbol rewriting, stub creation, optional per-cpu GOT conversion, and out-of-line ftrace stub allocation.

## Control Flow
Load-time setup starts in `module_frob_arch_sections`, which identifies `.stubs`, `.toc` or `.mygot`, dedotifies symbols when needed, and resizes stub/GOT sections based on sorted relocation tables and optional ftrace needs. `apply_relocate_add` then walks every `Elf64_Rela`, computes the resolved value, and applies the architecture-specific relocation semantics: direct 32/64-bit writes, TOC-relative forms, REL24 far-call stubbing, REL32/REL64 relative writes, PC-relative 34-bit patching, GOT redirection for moved per-cpu data, and entry-point optimization for ELFv2 large model code. Stub creation either builds a standard PPC64 far-branch sequence with function descriptor data or a special ftrace stub that reconstructs the kernel TOC from the PACA.

## Dependencies
Depends on PPC64 ABI rules, module section conventions, instruction patching, PACA TOC/kernelbase fields, dynamic ftrace support, optional PC-relative kernel mode, and generic module ELF metadata. Behavior changes materially across `CONFIG_PPC64_ELF_ABI_V1`, `CONFIG_PPC64_ELF_ABI_V2`, `CONFIG_PPC_KERNEL_PCREL`, `CONFIG_DYNAMIC_FTRACE`, and out-of-line ftrace support.

## Integration Points
This is the main PPC64 architecture module backend beneath `module.c`. It integrates with function-descriptor handling, livepatch-style symbol lookup, PACA-provided kernel TOC/kernelbase, ftrace trampoline resolution, and the module loader’s section allocator.

## Risks
This file encodes several mutually exclusive ABI models, so a mismatch between module ABI flags and kernel configuration causes immediate load rejection or subtle call/TOC corruption. Stub alignment, REL24 range handling, and GOT conversion for per-cpu data are especially fragile because they rewrite executable instructions and rely on carefully sized linker sections.

## Test/Build Signals
Build signals include ABI-specific configuration, presence of `.stubs` and `.mygot`/`.toc`, and optional ftrace sections such as `__patchable_function_entries`. Runtime confirmation includes successful module loads on both ELFv1 and ELFv2 kernels, correct long-distance calls through stubs, and working ftrace trampolines. Typical failures are relocation range errors, TOC restore complaints, or unresolved trampoline targets during module load.

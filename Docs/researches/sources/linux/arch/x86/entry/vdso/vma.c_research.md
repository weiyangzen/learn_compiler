# Research: sources/linux/arch/x86/entry/vdso/vma.c

## Purpose
Contains the kernel-side x86 logic for initializing vDSO images and mapping vDSO, vvar, and vclock pages into process address spaces at exec time.

## Important APIs/Data Structures
Key functions are `init_vdso_image`, `map_vdso`, `map_vdso_once`, `arch_setup_additional_pages`, `compat_arch_setup_additional_pages`, and `arch_syscall_is_vdso_sigreturn`. Important mappings are `vdso_mapping` and `vvar_vclock_mapping`, and the per-mm state lives in `mm->context.vdso` and `mm->context.vdso_image`.

## Control Flow
`init_vdso_image` applies alternative instructions to the embedded image. `map_vdso` finds a free area, installs the executable vDSO mapping, then the main vvar mapping, then the vclock PFN-mapped region; on failures it unmaps prior pieces and returns an error. Exec-time setup chooses `vdso64_image`, `vdsox32_image`, or `vdso32_image` based on ABI and enablement flags, while `arch_syscall_is_vdso_sigreturn` checks if a current IA32 syscall IP matches one of the 32-bit sigreturn landing pads.

## Dependencies
Depends on embedded `vdso_image` objects produced by the build system, mm special-mapping helpers, pvclock and Hyper-V clock sources, x86 ABI-specific global flags such as `vdso64_enabled` and `vdso32_enabled`, and symbol offsets recorded in each image.

## Integration Points
This is the runtime bridge from the build-time embedded vDSO images into live process address spaces. It integrates with exec/binfmt setup, compatibility-mode page mapping, sigreturn detection, and alternative patching of user-visible code blobs.

## Risks
Mapping code is sensitive to VMA accounting, page layout assumptions, and error unwinding. A bad size, symbol offset, or unmap length can corrupt userspace address-space setup. The `map_vdso_once` guard also protects against abuse of special mappings, so weakening it could create accounting or security problems.

## Test/Build Signals
Build signals are successful embedding of image objects and no static assertions or build bugs around page counts. Runtime signals are that new processes receive the right vDSO/vvar mappings for their ABI, `mremap` updates the saved vDSO base correctly, and vDSO sigreturn detection works for IA32 processes.

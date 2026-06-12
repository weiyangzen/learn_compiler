# Research: sources/linux/arch/loongarch/include/asm/kexec.h

## Purpose
Defines the LoongArch-side contract for kexec/kdump architecture state. The file comment highlights kexec.h for kexec copyright (c) 2022 loongson technology corporation limited.

## Important APIs/Data Structures
- macros/constants: KEXEC_SOURCE_MEMORY_LIMIT, KEXEC_DESTINATION_MEMORY_LIMIT, KEXEC_CONTROL_MEMORY_LIMIT, KEXEC_CONTROL_PAGE_SIZE, KEXEC_ARCH, ARCH_HAS_KIMAGE_ARCH, arch_kimage_file_post_load_cleanup
- structs: pt_regs, kimage_arch, kimage
- typedefs/aliases: kimage
- functions/hooks: crash_setup_regs, memcpy, prepare_frametrace, arch_kimage_file_post_load_cleanup, load_other_segments, void, kexec_reboot

## Control Flow
Control flow is mostly inline or deferred through helper declarations such as crash_setup_regs, memcpy, prepare_frametrace, arch_kimage_file_post_load_cleanup, load_other_segments, void. The header defines the sequencing rules and leaves the heavyweight implementation to architecture C or assembly code.

## Dependencies
- includes: <asm/stacktrace.h>, <asm/page.h>
- configuration toggles referenced directly: CONFIG_KEXEC_FILE, CONFIG_SMP
- externally provided symbols: kexec_efi_ops, kexec_elf_ops, load_other_segments, relocate_new_kernel_size, kexec_reboot, kexec_ready_to_reboot

## Integration Points
Integrated wherever generic kernel code needs a LoongArch-specific specialization. In practice these headers are consumed by architecture startup, scheduler, MM, tracing, driver, and low-level runtime code.

## Risks
This header is reused widely enough that a local-looking change can ripple into many call sites. The main risk is ABI drift between the declared contract here and the architecture code that implements it.

## Test/Build Signals
Build coverage depends on configuration such as CONFIG_KEXEC_FILE, CONFIG_SMP. The practical signal is that LoongArch kernels compile cleanly with those options on and the related runtime path executes without architecture-specific warnings.

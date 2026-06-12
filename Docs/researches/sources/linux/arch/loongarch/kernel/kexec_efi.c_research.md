# Research: sources/linux/arch/loongarch/kernel/kexec_efi.c

## Purpose
Loads EFI/PE-format LoongArch kernels for `kexec_file_load`, placing the image and auxiliary segments while respecting the image header contract.

## Important APIs/Data Structures
Key types: `loongarch_image_header`, `kimage`, `kexec_buf`, `kexec_segment`, `kexec_file_ops`. Key entry points: `efi_kexec_probe`, `efi_kexec_load`, `kexec_efi_ops`.

## Control Flow
The loader first validates that the supplied buffer contains a LoongArch PE image header and a non-zero advertised kernel size. It then configures a `kexec_buf`, repeatedly tries to place the kernel segment with `kexec_add_buffer`, invokes `load_other_segments` to fit initrd and cmdline data around that choice, and on success computes `image->start` from the loaded segment base plus `kernel_entry` relative to `text_offset`. Important configuration context in-file is `CONFIG_RELOCATABLE`.

## Dependencies
Direct dependencies visible in this file include `linux/err.h`, `linux/errno.h`, `linux/kernel.h`, `linux/kexec.h`, `linux/pe.h`, `linux/string.h`, `asm/byteorder.h`, `asm/cpufeature.h`, `asm/image.h`.

## Integration Points
Integration happens through the `kexec_file_ops` table consumed by the generic `kexec_file_load` path and through `load_other_segments`, which attaches the initrd and command line segments expected by the next kernel.

## Risks
Image-placement logic is fragile: wrong header validation, alignment, or start-address math can produce a second kernel that loads successfully but jumps into the wrong physical address range.

## Test/Build Signals
Useful signals are successful compile/link plus end-to-end `kexec_file_load` coverage with a LoongArch EFI/PE kernel image, including cases where segment placement must retry because initrd/cmdline reservations collide with the first choice.

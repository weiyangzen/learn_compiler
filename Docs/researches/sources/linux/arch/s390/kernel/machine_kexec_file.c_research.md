# Research: sources/linux/arch/s390/kernel/machine_kexec_file.c

## Purpose
Implements the shared s390 `kexec_file_load` assembly pipeline around the individual image loaders: signature verification, purgatory setup, initrd placement, IPL report embedding, relocation application, and post-load cleanup.

## Important APIs/Data Structures
- `kexec_file_loaders[]`: ordered loader list, with ELF first and raw-image fallback second.
- `s390_verify_sig()`: secure-IPL signature verifier for kernel images.
- Component builders: `kexec_file_update_purgatory()`, `kexec_file_add_purgatory()`, `kexec_file_add_initrd()`, `kexec_file_add_ipl_report()`.
- Main pipeline: `kexec_file_add_components()`.
- Relocation/post-load hooks: `arch_kexec_apply_relocations_add()` and `arch_kimage_file_post_load_cleanup()`.
- Uses `struct s390_load_data` to carry running placement state, report state, and the target parm area pointer.

## Control Flow
- Signature verification is skipped unless the machine was securely IPLed; otherwise it expects the module-signature trailer format and verifies the PKCS#7 payload against secondary, then optional platform, keyrings.
- `kexec_file_add_components()` initializes an IPL report, invokes the selected kernel-loader callback, validates that the image contains a large enough parm area and command-line buffer, copies the command line, optionally records oldmem for crash kernels, then adds initrd, purgatory, and the final IPL report.
- `kexec_file_update_purgatory()` writes symbols such as `kernel_entry`, `kernel_type`, and crash-memory bounds into purgatory.
- `kexec_file_add_ipl_report()` appends certificate payloads after the serialized report structure, stores the final report in `image->arch.ipl_buf`, and patches the lowcore IPL parameter-block pointer inside the loaded kernel image.
- `arch_kexec_apply_relocations_add()` walks purgatory relocations and delegates architecture relocation writes to `arch_kexec_do_relocs()`, remapping `R_390_PLT32DBL` to `R_390_PC32DBL`.

## Dependencies
- Depends on `ipl.c` report helpers and preserved certificate lists, generic kexec-file support, purgatory symbol helpers, module-signature parsing, and ELF relocation definitions.
- Uses `asm/boot_data.h` and `asm/setup.h` for architecture load offsets and parm-area semantics.

## Integration Points
- `kexec_elf.c` and `kexec_image.c` both feed into `kexec_file_add_components()`.
- The generic purgatory loader relies on the relocation hook and symbol-update helpers in this file.
- Post-load cleanup frees the vmalloc’ed IPL report buffer after the generic image cleanup path runs.

## Risks
- This code bridges several binary contracts at once: kernel image layout, parmarea layout, lowcore IPL pointer placement, PKCS#7 trailer layout, and purgatory symbol names.
- A loader bug may succeed at build/load time but produce a nonbootable kexec image.
- Signature validation is intentionally tied to secure IPL state; policy changes elsewhere can alter whether unsigned images are accepted.

## Test/Build Signals
- Runtime validation comes from `kexec_file_load` for ELF and raw images, with and without initrd/cmdline, and from secure-boot signature acceptance/rejection.
- No local tests exist; the strongest signal is successful handoff into the newly loaded kernel plus correct cleanup afterward.

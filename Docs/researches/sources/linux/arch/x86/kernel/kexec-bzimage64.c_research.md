# Research: sources/linux/arch/x86/kernel/kexec-bzimage64.c

## Purpose
This file implements the x86_64 file-based kexec loader for bzImage kernels. It validates the incoming kernel image, allocates/load-addresses for purgatory, boot params, kernel, initrd, and setup-data payloads, then populates boot protocol structures so the next kernel can boot through the normal 64-bit bzImage entry path.

## Important APIs/data structures
- `struct bzimage64_data`: loader-private cleanup state, currently holding the temporary bootparams buffer.
- `bzImage64_probe()`: validates boot protocol signature, flags, 64-bit capability, and paging constraints.
- `bzImage64_load()`: main loader that places purgatory, boot params, kernel, initrd, and entry registers.
- `setup_boot_parameters()`: fills screen info, E820, EFI state, DTB, IMA, KHO, RNG seed, and EDD data.
- Helper writers such as `setup_cmdline()`, `setup_initrd()`, `setup_e820_entries()`, `setup_rng_seed()`, `setup_efi_state()`, `setup_dtb()`, `setup_ima_state()`, and `setup_kho()`.
- `const struct kexec_file_ops kexec_bzImage64_ops`: exported loader interface.

## Control flow
The file loader first calls `bzImage64_probe()` to ensure the image is a relocatable 64-bit bzImage with adequate protocol revision and host compatibility. `bzImage64_load()` then optionally loads crash segments and dm-crypt key metadata, loads purgatory, allocates one consolidated bootparams/misc buffer, copies the incoming setup header, places the kernel and optional initrd into acceptable memory ranges, and constructs the final command line. It retrieves and updates the purgatory symbol `entry64_regs` so purgatory can jump to `kernel_load_addr + 0x200` with `%rsi` pointing at boot params. Finally `setup_boot_parameters()` layers in memory map and firmware/setup-data state. Cleanup later frees the temporary bootparams buffer through `bzImage64_cleanup()`.

## Dependencies
- Generic kexec buffer placement helpers such as `kexec_add_buffer()`, `kexec_load_purgatory()`, and purgatory symbol accessors.
- x86 boot protocol structures from `asm/bootparam.h`.
- EFI helpers, flattened device tree helpers, crash dump helpers, RNG, IMA, sysfb display state, and E820 tables.
- Optional features gated by `CONFIG_EFI`, `CONFIG_OF_FLATTREE`, `CONFIG_IMA_KEXEC`, `CONFIG_KEXEC_HANDOVER`, and `CONFIG_CRASH_DUMP`.

## Integration points
- Registered in `kexec_file_loaders[]` from `machine_kexec_64.c`.
- Consumes global boot state from the currently running kernel to synthesize the next kernel’s `boot_params`.
- Interacts with purgatory symbols and crash dump metadata for crash kernels.

## Risks
- Command line size accounting is strict and can fail when crash or dm-crypt metadata expansion exceeds `header->cmdline_size`.
- The bootparams buffer aggregates many optional payloads; size calculations must stay aligned with helper writers or setup-data chains can overlap.
- EFI and DTB carry-over depend on current boot environment validity, so stale firmware state can propagate into the next kernel.
- The loader enforces 5-level paging compatibility and 64-bit EFI requirements, which can reject otherwise plausible kernels on unsupported hosts.

## Test/build signals
- Build signal is presence of `kexec_bzImage64_ops` in x86_64 `CONFIG_KEXEC_FILE` kernels.
- Runtime signals include successful `kexec_file_load` of a bzImage64 and expected crash-kernel command-line augmentation.
- Debug prints describe chosen load addresses and final E820 map when kexec debugging is enabled.

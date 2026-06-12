# Research: sources/linux/arch/s390/kernel/kexec_image.c

## Purpose
Provides the permissive raw-image `kexec_file_load` backend for s390, used when the kernel blob is not treated as an ELF executable.

## Important APIs/Data Structures
- `s390_kexec_image_ops`: loader vtable with `.probe`, `.load`, and optional `.verify_sig`.
- `s390_image_probe()`: always returns success.
- `s390_image_load()`: delegates to `kexec_file_add_components()` with `kexec_file_add_kernel_image()`.
- `kexec_file_add_kernel_image()`: maps the entire kernel buffer as one component, records parm area location, and adds a signed+verified IPL report component.

## Control Flow
- Probe path always succeeds because the backend is the fallback loader.
- Load path wraps the full kernel buffer in a single `kexec_buf`, chooses physical placement starting at zero or `crashk_res.start`, records where the parm area lives, updates aggregate size, and adds the buffer to the image.

## Dependencies
- Depends on generic kexec file-loader APIs and s390 boot constants from `asm/setup.h`.
- Uses the shared report-building and post-processing pipeline in `machine_kexec_file.c`.

## Integration Points
- `machine_kexec_file.c` places this loader after the ELF loader, so it receives any input not claimed by `s390_kexec_elf_ops`.
- Signature verification reuses `s390_verify_sig()` when configured.

## Risks
- Because the probe is intentionally unconditional, all non-ELF validation burden falls on shared loader checks and on the booted image itself.
- The code assumes the raw buffer embeds a valid parm area at the architecture-defined offset.

## Test/Build Signals
- Runtime coverage comes from `kexec_file_load` of raw image formats or intentionally malformed non-ELF input.
- There are no file-local tests; failure modes show up at load time or during the subsequent kexec boot.

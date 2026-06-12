# Research: sources/linux/arch/s390/kernel/kexec_elf.c

## Purpose
Provides the ELF-flavored `kexec_file_load` loader for s390 kernels, validating the input image and copying PT_LOAD segments into the load plan used by the shared file-loader pipeline.

## Important APIs/Data Structures
- `s390_kexec_elf_ops`: exported loader vtable with `.probe`, `.load`, and optional `.verify_sig`.
- `s390_elf_probe()`: recognizes ELF by magic only.
- `s390_elf_load()`: validates executable ELF structure before delegating to the common component loader.
- `kexec_file_add_kernel_elf()`: iterates program headers, adds loadable segments, and identifies the segment containing the kernel entry/parm area.
- Uses `struct kexec_buf`, `struct kimage`, and `struct s390_load_data`.

## Control Flow
- Probe path returns `-ENOEXEC` only when the ELF magic is missing, intentionally allowing real validation to stay in the ELF loader instead of falling through to the raw image loader.
- Load path checks class, type, architecture, header sizing, segment table bounds, and rejects `PT_INTERP`.
- The segment-adder loops over PT_LOAD entries, computes physical placement, records the segment covering the kernel entry as `data->kernel_buf/kernel_mem/parm`, adds signed+verified report entries, and calls `kexec_add_buffer()` for each segment.
- The load fails if no PT_LOAD data contributed to `data->memsz`.

## Dependencies
- Depends on generic kexec file-loader APIs and s390 boot constants like `STARTUP_KDUMP_OFFSET` and `PARMAREA`.
- Integrates with the secure-IPL report helpers in `ipl.c`.

## Integration Points
- `machine_kexec_file.c` lists `s390_kexec_elf_ops` first in `kexec_file_loaders[]`, so ELF is tried before the generic image loader.
- Signature verification delegates to `s390_verify_sig()` when enabled.

## Risks
- The probe intentionally under-validates, so the loader must remain strict to prevent malformed ELF images from reaching the permissive raw-image path.
- Entry-segment detection assumes the kernel entry falls inside one PT_LOAD segment; unusual ELF layouts could be rejected.
- Address calculations for crash kernels add `crashk_res.start`, which must remain consistent with the rest of the crash-loader pipeline.

## Test/Build Signals
- Runtime validation comes from successful `kexec_file_load` of signed and unsigned ELF kernels and proper rejection of malformed headers.
- No direct tests are present; failures typically show up as load-time `-EINVAL` or bad boot transitions after kexec.

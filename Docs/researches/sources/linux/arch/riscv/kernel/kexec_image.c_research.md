# Research: sources/linux/arch/riscv/kernel/kexec_image.c

## Purpose
Implements flat Linux `Image` loading for `kexec_file_load` on RISC-V.

## Important APIs/Data Structures
- Loader backend `const struct kexec_file_ops image_kexec_ops`.
- `image_probe()` validates `struct riscv_image_header`.
- `image_load()` performs the actual placement.

## Control Flow
The probe verifies the buffer is large enough and, for newer header versions, checks the `magic2` field. The load path rejects zero `image_size`, validates the image endianness against the running kernel, builds a `kexec_buf` that uses the header’s text offset and total image size, adds the kernel buffer to the image, records `image->start`, logs the load address, and then adds initrd/cmdline/DTB segments through `load_extra_segments()`.

## Dependencies
Depends on `asm/image.h`, PE/endian helpers, generic kexec buffering, and the shared extra segment helper.

## Integration Points
Registered alongside the ELF loader in `machine_kexec_file.c` and selected when the input file looks like a bootable RISC-V `Image`.

## Risks
- Misinterpreting endianness or header fields makes the loaded image unbootable.
- `buf_align = text_offset` encodes a boot protocol assumption that must remain consistent with the image header specification.

## Test/Build Signals
- Runtime `pr_info` log for the loaded kernel address is the main positive signal.

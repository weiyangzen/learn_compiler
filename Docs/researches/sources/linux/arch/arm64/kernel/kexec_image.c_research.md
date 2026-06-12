# Research: sources/linux/arch/arm64/kernel/kexec_image.c

## Purpose
Implements the `Image`-format loader used by `kexec_file_load()` on arm64.

## Important APIs/Data Structures
The main functions are `image_probe()` and `image_load()`, exported through `kexec_image_ops`. The loader consumes `struct arm64_image_header`, `struct kexec_buf`, and the generic kexec segment array.

## Control Flow
`image_probe()` validates buffer size and the arm64 `Image` magic. `image_load()` then enforces a nonzero image size, checks endianness compatibility and supported translation granule size from the image flags, tries to place the kernel segment with the required alignment and `text_offset`, and repeatedly retries placement if `load_other_segments()` cannot fit initrd/cmdline/DTB around the chosen hole. On success it adjusts the final segment start by `text_offset` and records `image->start`.

## Dependencies
Depends on arm64 image header definitions, runtime CPU-feature capability checks for mixed endianness and page granules, generic kexec buffer placement, and the `load_other_segments()` helper from `machine_kexec_file.c`.

## Integration Points
Registered in `kexec_file_loaders[]` so the generic kexec-file framework can select it for arm64 `Image` binaries, with optional PE signature verification when configured.

## Risks
Placement retries are necessary because the kernel segment position constrains every following segment; bugs there can reject valid layouts or accept impossible ones. Header flag interpretation must match the boot protocol exactly, especially for endianness and granule encoding.

## Test/Build Signals
Runtime errors include invalid headers and inability to find a suitable kernel location. Build signals include optional `CONFIG_KEXEC_IMAGE_VERIFY_SIG` support.

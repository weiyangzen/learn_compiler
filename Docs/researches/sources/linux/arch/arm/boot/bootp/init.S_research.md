# Research: sources/linux/arch/arm/boot/bootp/init.S

## Purpose
This assembly stub is the executable prefix for the `bootp` image. It copies the appended initrd to its target physical address, ensures the ARM ATAG list contains an `ATAG_CORE`, appends an `ATAG_INITRD2` entry, and then branches into the embedded kernel image.

## Important APIs/data structures
- `_start` is the image entry point.
- The local `data` object stores linker-supplied `initrd_start`, `initrd_phys`, `initrd_size`, `ATAG_CORE`, `ATAG_INITRD2`, and `params_phys` values.
- `move` is a small block-copy routine used to relocate the initrd.

## Control flow
- `_start` computes the load base via `lr`, loads source/destination/size from `data`, and copies the appended initrd to `initrd_phys`.
- It then inspects the tag list at `params_phys`; if the first tag is not `ATAG_CORE`, it synthesizes a minimal `ATAG_CORE` entry.
- Next it walks to the end of the tag list, appends a four-word `ATAG_INITRD2` entry, and branches to `kernel_start`.

## Dependencies
- Relies on linker-defined symbols provided by `bootp/Makefile`.
- Assumes an ATAG-style boot interface rather than a pure DT boot path.

## Integration points
- Hands off to `kernel_start`, which is defined in `kernel.S`.
- Consumes the binary initrd content embedded by `initrd.S`.

## Risks
- The copy loop assumes aligned block copying in 32-byte chunks and a valid destination region.
- All parameter correctness depends on the Makefile's physical-address calculations; bad values here lead to destructive memory overlap before the kernel is running.

## Test/build signals
- There are no runtime prints; validation is indirect through successful boot of a `bootpImage` with a usable initrd visible to the kernel.

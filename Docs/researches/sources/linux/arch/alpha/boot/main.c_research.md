# Research: sources/linux/arch/alpha/boot/main.c

## Purpose
`main.c` is the classic Alpha SRM bootloader for loading an uncompressed `vmlinux` directly from the firmware-selected boot device. Unlike the BOOTP stubs, it opens the device via SRM callbacks, reads the kernel payload into memory, seeds boot arguments, and transfers control.

## Important APIs/data structures
- `struct hwrpb_struct *hwrpb`, `struct pcb_struct pcb_va[1]`: firmware/PAL state.
- `find_pa()`, `pal_init()`: virtual-to-physical translation and PAL switching logic shared conceptually with the BOOTP loaders.
- `openboot()`: reads `ENV_BOOTED_DEV` and calls `callback_open()`.
- `close(dev)`: wraps `callback_close()`.
- `load(dev, addr, count)`: reads the booted file via `callback_read()`, skipping the already-loaded boot block region.
- `runkernel()`: sets up the initial stack and returns into `START_ADDR`.

## Control flow
`start_kernel()` prints its banner, verifies the expected 8 KiB page size, performs `pal_init()`, opens the SRM-selected boot device, and reads `KERNEL_SIZE` bytes of kernel image to `START_ADDR`. It then fetches `ENV_BOOTED_OSFLAGS`, stores the resulting command line in `ZERO_PGE`, prints a success message, and calls `runkernel()`. If any stage fails, it prints the failure and returns; if the kernel unexpectedly returns, it spins briefly and halts.

## Dependencies
- SRM callback interfaces from `asm/console.h`.
- HWRPB/PAL data structures from `asm/hwrpb.h`.
- `ksize.h` for `KERNEL_SIZE`.
- `switch_to_osf_pal` from `head.S`.

## Integration points
- Reads firmware environment variables `ENV_BOOTED_DEV`, `ENV_BOOTED_FILE`, and `ENV_BOOTED_OSFLAGS`.
- Populates the Alpha kernel zero page contract before the jump.
- Shares PAL initialization strategy with the BOOTP-specific loaders.

## Risks
- The file explicitly does not implement boot-file indirection beyond warning if `ENV_BOOTED_FILE` is non-empty.
- The read size must match `KERNEL_SIZE` exactly; short reads abort boot.
- It assumes SRM callbacks remain safe throughout the loading sequence because it does not relocate the stack or image the way the BOOTP paths do.

## Test/build signals
- Inclusion of `ksize.h` shows the image size is baked in at build time.
- Validation is inherently integration/firmware based: successful device open, callback reads, and kernel handoff are the relevant signals.

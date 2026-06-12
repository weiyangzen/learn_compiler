# Research: sources/linux/arch/alpha/boot/bootp.c

## Purpose
`bootp.c` implements an SRM-loaded BOOTP bootstrap for uncompressed Alpha kernels. It validates the hardware restart parameter block (HWRPB), switches into OSF PALcode, relocates the kernel image and optional initrd away from the loader image, prepares the zero page argument area, and jumps to `START_ADDR`.

## Important APIs/data structures
- `struct hwrpb_struct *hwrpb = INIT_HWRPB`: binds the boot stub to the firmware-provided HWRPB at the architected address.
- `struct pcb_struct pcb_va[1]`: temporary PAL PCB used during `switch_to_osf_pal`.
- `find_pa(unsigned long *vptb, void *ptr)`: translates virtual addresses through the virtual page table (`VPTB`).
- `pal_init()`: fills the temporary PCB, invokes `switch_to_osf_pal`, updates `percpu->pal_revision`, and flushes TLB state with `tbia()`.
- `load(dst, src, count)`: wrapper over `memcpy` used for relocation.
- `runkernel()`: assembly jump into `START_ADDR`.
- Constants/macros: `VPTB`, `L1`, `KERNEL_ORIGIN`, `ZERO_PGE`, `START_ADDR`, `KERNEL_SIZE`, `PAGE_SIZE`.

## Control flow
`start_kernel()` prints a loader banner, validates 8 KiB pages and the expected VPTB address, and calls `pal_init()`. It computes a page-aligned initrd destination beyond several kernel-size staging regions, moves the stack below that region with `move_stack()`, reads `ENV_BOOTED_OSFLAGS` into a static buffer, then stops using SRM callbacks. The code optionally copies the embedded initrd, copies the kernel image first to a high temporary slot (`START_ADDR + 4*KERNEL_SIZE`) and then to `START_ADDR`, clears `ZERO_PGE`, stores boot flags there, appends initrd metadata at `ZERO_PGE + 256`, and finally branches to the kernel entry.

## Dependencies
- Linux utility headers for `memcpy`, `memset`, `strcpy`, `PAGE_SIZE`, and types.
- Alpha firmware/boot interfaces from `asm/console.h`, `asm/hwrpb.h`, and `asm/io.h`.
- External assembly helpers in `head.S`: `switch_to_osf_pal`, `move_stack`.
- Build-time size constants from local `ksize.h`.

## Integration points
- Consumes SRM callback services through `callback_getenv()` and `srm_printk()`.
- Relies on HWRPB and per-CPU PAL metadata layout from `asm/hwrpb.h`.
- Hands control to the linked kernel image contract at `START_ADDR` with command line and initrd info encoded in the zero page.
- Shares low-level PAL switching code with the other Alpha boot stubs.

## Risks
- Relocation logic assumes the hard-coded staging offsets avoid overlap with the SRM-loaded image; unusual firmware placement could still break it.
- The code intentionally avoids callbacks after stack/image movement; violating that comment would risk corruption.
- Static environment buffers are used to avoid stack clobbering, which signals tight memory/stack constraints.
- Failure paths mostly print and return or halt; there is no recovery path if PAL switch or layout assumptions fail.

## Test/build signals
- Includes generated `utsrelease.h` and local `ksize.h`, so it is tied to the kernel build system generating exact image-size constants.
- Presence of `INITRD_IMAGE_SIZE` conditionals shows separate build variants for embedded initrd and non-initrd BOOTP images.
- Successful operation depends on Alpha firmware conventions: 8 KiB pages, VPTB at `0x200000000`, and SRM callback availability.

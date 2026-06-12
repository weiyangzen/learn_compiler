# Research: sources/linux/arch/alpha/boot/bootpz.c

## Purpose
`bootpz.c` is the compressed-kernel BOOTP loader for Alpha. It performs the same early firmware/PAL setup as the plain BOOTP stub, but adds overlap detection, in-place-or-staged decompression, initrd relocation, and final kernel movement before jumping into the decompressed image.

## Important APIs/data structures
- `struct hwrpb_struct *hwrpb`, `struct pcb_struct pcb_va[1]`: same firmware/PAL state objects used by the other boot stubs.
- `find_pa(unsigned long address)`: physical translation helper via `VPTB`.
- `check_range(vstart, vend, kstart, kend)`: walks virtual pages, maps them to physical/KSEG addresses, and detects overlap with target kernel ranges.
- `pal_init()`, `runkernel()`, `move_stack()`: firmware/PAL and handoff primitives.
- `decompress_kernel(destination, source, ksize, kzsize)`: external decompressor entry from `misc.c`.
- Address-plan macros: `V_BOOT_IMAGE_START/END`, `V_DATA_START/END`, `K_KERNEL_IMAGE_START/END`, `K_COPY_IMAGE_START/END`, `K_INITRD_START`, `NEXT_PAGE`.
- `SP_on_entry`: records the virtual stack top so overlap checks include the loaded stack.

## Control flow
`start_kernel()` records the incoming stack pointer, validates HWRPB page size and VPTB, switches PALcode, and fetches boot flags from SRM. It then checks whether the bootstrapper code overlaps the kernel destination and halts on that fatal case. Next it checks whether the compressed-image/data/stack region overlaps the decompression target area. If so, it moves the decompression destination upward page by page until the overlap disappears and marks `must_move = 1`. It calls `decompress_kernel()` using either the final kernel slot or a temporary copy area, always copies the initrd to a safe destination when present, moves the decompressed kernel to `START_ADDR` if required, relocates the stack below the initrd staging area before that copy, prepares `ZERO_PGE` with boot flags and initrd metadata, and jumps to the kernel.

## Dependencies
- Same Alpha boot dependencies as `bootp.c`: `asm/console.h`, `asm/hwrpb.h`, `asm/io.h`, `switch_to_osf_pal`, `move_stack`.
- Local generated `kzsize.h` for compressed and uncompressed image size constants.
- `decompress_kernel()` from `misc.c`.
- Compile-time `INITRD_IMAGE_SIZE` toggles.

## Integration points
- Coordinates tightly with `misc.c` by passing the compressed payload start (`V_DATA_START`) and destination plan.
- Uses HWRPB page tables and KSEG constants from Alpha MM headers to reason about virtual-to-physical overlap.
- Encodes kernel command line and initrd information in the zero page exactly as the Alpha kernel entry path expects.
- Shares PAL/stack relocation assembly helpers with `head.S`.

## Risks
- The file documents that extra debug printing can corrupt the image due to stack pressure; diagnostics are intentionally sparse.
- Overlap handling depends on page-by-page probing and several fixed layout macros; mistakes here would silently corrupt the decompressed kernel.
- `__kmalloc()` is stubbed to return `NULL`, so any unexpected allocator use inside the decompressor path would fail badly.
- Temporary workspace size (`MALLOC_AREA_SIZE`) is a hard-coded 2 MiB heuristic.

## Test/build signals
- Inclusion of generated `kzsize.h` indicates the build embeds exact compressed and uncompressed sizes.
- `DEBUG_*` compile-time toggles suggest this file is usually validated by controlled boot testing rather than unit tests.
- The `INITRD_IMAGE_SIZE` branches and overlap logic imply multiple image-layout permutations need boot-time validation.

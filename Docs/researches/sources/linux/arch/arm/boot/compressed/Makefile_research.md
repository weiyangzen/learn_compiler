# Research: sources/linux/arch/arm/boot/compressed/Makefile

## Purpose
This Makefile builds the ARM self-decompressing kernel image. It chooses decompressor helper objects, optional debug support, DT conversion code, and compression back-end integration, then links the decompressor ELF used to generate `zImage`.

## Important APIs/data structures
- `HEAD = head.o` and `OBJS += misc.o decompress.o` establish the decompressor core.
- Conditional object additions include `debug.o`, `font.o`, `head-sa1100.o`, `head-xscale.o`, `head-sharpsl.o`, and `big-endian.o`.
- `libfdt_objs := fdt_rw.o fdt_ro.o fdt_wip.o fdt.o` captures the embedded libfdt subset.
- `compress-*` selects the compression implementation for `piggy_data`.
- `LDFLAGS_vmlinux` injects `_kernel_bss_size`, optional `zreladdr`, endianness flags, and linker-script handling.

## Control flow
- Kbuild first assembles the object list based on kernel config: debug transport, CPU family, endianness mode, ATAG-to-FDT compatibility, and OF support all change the object set.
- The Makefile then compresses `../Image` into `piggy_data`, turns that into `piggy.o`, and links the decompressor `vmlinux` with `head.o`, helper objects, optional EFI stub archive, and the linker script.
- Symbol checks reject unsafe private `.bss` symbols because the decompressor's PIC relocation model cannot handle them.

## Dependencies
- Consumes many config symbols from ARM Kconfig and Kconfig.debug, including `DEBUG_UNCOMPRESS`, `USE_OF`, `ARM_ATAG_DTB_COMPAT`, `AUTO_ZRELADDR`, `EFI_STUB`, and the selected compression format.
- Pulls in generated kernel image `../Image`, libfdt sources, and the generic compression helper sources under `lib/`.

## Integration points
- Feeds the `zImage` target in `arch/arm/boot/Makefile`.
- The debug and DT compatibility choices here determine which helper source files in this directory are compiled.

## Risks
- The decompressor is constrained by PIC and relocation rules; the explicit bad-symbol check is a sign that seemingly harmless symbol-scope changes can break runtime relocation.
- Build behavior is highly config-sensitive, especially around endianness, XIP/ROM booting, and early debug output.

## Test/build signals
- Successful decompressor linking and `piggy_data` generation are the primary build signals.
- Explicit checks emit failures for multiple `ZRELADDR` values, unresolved symbols, and unsafe local `.bss` symbols.

# Research: sources/linux/arch/s390/boot/vmlinux.lds.S

## Purpose
This is the linker script for the s390 boot image. It fixes the absolute layout expected by IPL and the decompressor, gathers specialized metadata sections such as .vmlinux.info and decompressor symbols, embeds the compressed payload and secure-boot trailer, and asserts that unsupported dynamic-linkage sections remain empty.

## Important APIs/Data Structures
Its important exported symbols include startup as ENTRY, _head/_ehead, the boot-data boundaries, _stack_start/_stack_end, _vmlinux_info, _decompressor_syms_start/_end, _decompressor_end, __vmlinux_relocs_64_start/_end, _compressed_start/_end, and _end. It also defines section placement rules for .ipldata, .parmarea, .boot data, decompressor BSS, compressed payload, and secure-boot trailer.

## Control Flow
The script lays out sections at fixed addresses: .ipldata starts at 0, the head text begins at IPL_START, parmarea is forced to PARMAREA, normal text and rodata follow, then boot data and decompressor BSS with dedicated stacks, then vmlinux metadata, decompressor symbol strings, relocation records, the compressed payload or uncompressed image padding, and finally the secure-boot trailer. ASSERT directives reject unexpected GOT/PLT or .rela usage so the early boot image stays free of dynamic relocation requirements.

## Dependencies
It depends on generic and s390 vmlinux linker macros, boot.h constants such as IPL_START and BOOT_STACK_SIZE, and on the rest of the boot build populating the expected custom sections. Startup and printk logic also depend on the emitted symbol names.

## Integration Points
head.S, decompressor.c, printk.c, startup.c, and boot.h all consume symbols defined here. The script is therefore the structural glue between the compiled objects and the hardware-visible image format.

## Risks
This is a high-risk file because section placement mistakes can break both firmware loading and later relocation logic. The explicit ASSERTs help catch one class of problem, but offset mismatches between this script and struct vmlinux_info or assembly assumptions would still be catastrophic.

## Test/Build Signals
Link-time success and satisfied ASSERTs are the main build signals. Runtime signals include successful IPL, working symbolization from the .decompressor.syms section, correct decompressor stack usage, and valid access to the compressed payload and relocation tables.

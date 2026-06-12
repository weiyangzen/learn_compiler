# Research: sources/linux/arch/s390/boot/decompressor.c

## Purpose
This file is the boot decompressor wrapper for compressed s390 kernels. It selects the right generic decompression backend at build time, reserves a small early heap immediately after the decompressor image, and exposes a tiny API that startup.c uses to find safe staging space and inflate the compressed kernel payload.

## Important APIs/Data Structures
The important local API is mem_safe_offset, which reports the first page-aligned address after the decompressor plus its heap, and deploy_kernel, which invokes __decompress over the _compressed_start.._compressed_end payload into a caller-supplied destination. Important local state is free_mem_ptr/free_mem_end_ptr and the BOOT_HEAP_SIZE selection that varies by compression format. The file also provides decompress_error as the boot-specific fatal error hook passed into the generic decompressors.

## Control Flow
At build time, preprocessor conditionals include exactly one or more generic decompressor implementations depending on CONFIG_KERNEL_* compression settings. At runtime startup.c computes a safe destination, then deploy_kernel calls __decompress with the compressed image and destination bounds; on failure, decompress_error optionally dumps the boot ring buffer when bootdebug is enabled and halts via boot_panic.

## Dependencies
It depends on asm boot_data and page definitions, boot.h services such as boot_panic and boot_rb_dump, linker symbols for the compressed payload and image end, and the generic lib/decompress_* implementations selected by configuration.

## Integration Points
startup.c uses mem_safe_offset to avoid self-overwrite and deploy_kernel to materialize the decompressed image at the chosen physical load address. The linker script must provide _compressed_start, _compressed_end, _end, and the vmlinux.image_size metadata consumed here.

## Risks
Heap sizing is configuration-sensitive; if a backend starts needing more temporary space than BOOT_HEAP_SIZE allows, decompression will fail very early. The code also assumes vmlinux.image_size is trustworthy and that the chosen output range does not overlap the decompressor image or heap.

## Test/Build Signals
The strongest build signal is successful inclusion of the selected generic decompressor source for the configured compression mode. Runtime validation comes from startup progressing past deploy_kernel without hitting decompress_error and from the decompressed image size matching later bootdata and relocation expectations.

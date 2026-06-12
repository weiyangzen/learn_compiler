# Research: sources/linux/arch/x86/boot/memory.c

## Purpose
Collects physical memory information from legacy BIOS interfaces during setup. It prefers the E820 memory map but also fills older `e801` and `0x88` style fields for compatibility.

## Important APIs/Data Structures
- `detect_memory_e820` walks INT 15h E820 and stores entries into `boot_params.e820_table`.
- `detect_memory_e801` fills `boot_params.alt_mem_k` from the older extended-memory BIOS call.
- `detect_memory_88` fills `boot_params.screen_info.ext_mem_k` from the oldest memory-size BIOS call.
- `detect_memory` invokes the three probes in preference order.

## Control Flow
Setup code calls `detect_memory`, which first attempts E820 and records as many RAM descriptors as fit in the fixed table. It then makes the older E801 and AH=0x88 calls regardless, preserving compatibility fields that some later kernel code or old tools still expect. The E820 path uses a temporary static buffer because some BIOSes mutate only changed fields across iterations.

## Dependencies
Depends on `boot.h`, BIOS register setup from `regs.c`, and INT 15h firmware behavior. The output format is constrained by the x86 boot parameter block.

## Integration Points
This is the earliest authoritative memory-layout source for the kernel boot path. Later decompression, KASLR, and generic memory initialization all rely on the `boot_params` fields populated here.

## Risks
The code already documents several BIOS quirks, including missing SMAP signatures and partially updated E820 buffers. Because the destination table is fixed-size, unusually fragmented maps are truncated rather than dynamically extended.

## Test/Build Signals
Build signal is straightforward setup-object compilation. Runtime signal is a plausible E820 map and compatibility memory fields in `boot_params`, which later stages use for placement and memory management.

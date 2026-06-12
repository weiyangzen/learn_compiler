# Research: sources/linux/arch/x86/boot/compressed/head_32.S

## Purpose
This file is the 32-bit entry path for the compressed x86 kernel. It relocates the decompressor to a safe in-place location, clears BSS, invokes `extract_kernel`, and jumps to the uncompressed kernel entry.

## Important APIs/Data Structures
- Exported entry point: `startup_32`.
- Local relocated continuation: `.Lrelocated`.
- Static data: a small GDT and the decompressor stack region `boot_stack`.
- It passes the real-mode parameter pointer in `%esi` and the decompressed output target in `%ebp`.

## Control Flow
- `startup_32` disables interrupts, computes the runtime relocation delta using a local call/pop trick, and loads a temporary GDT.
- It chooses a relocation/output base, honoring `CONFIG_RELOCATABLE` alignment when enabled.
- It moves the compressed image backward to the end of its buffer so in-place decompression is safe.
- It reloads the GDT from the relocated copy and jumps to `.Lrelocated`.
- `.Lrelocated` zeros `.bss`, calls `extract_kernel`, and jumps to the returned kernel entry point.

## Dependencies
- Depends on boot constants and offsets from asm headers such as `bootparam.h`, `boot.h`, and `asm-offsets.h`.
- Calls external C entry `extract_kernel`.

## Integration Points
- Built by `boot/compressed/Makefile` as `head_32.o` when `BITS=32`.
- The relocation and decompression layout assumptions are matched by comments and consumers in `kaslr.c` and the surrounding boot build flow.

## Risks
- This is hand-written position-sensitive assembly; even small address-layout changes can break decompression.
- The code deliberately overwrites its original location after relocation, so ordering and stack placement are critical.
- Any mismatch with expected bootloader register conventions would fail very early and often silently.

## Test/Build Signals
- Successful assembly and linkage into the compressed `vmlinux` are the build signals.
- Runtime validation is simply successful 32-bit compressed-kernel startup and handoff to the extracted kernel.

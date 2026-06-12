# Research: sources/linux/arch/arm/boot/compressed/misc.h

## Purpose
Declares the decompressor-side public interface shared between the ARM assembly bootstrap, the C runtime, and architecture-specific uncompress helpers.

## Important APIs/Data Structures
It exposes `error`, `__div0`, `decompress_kernel`, `__fortify_panic`, `atags_to_fdt`, `fdt_check_mem_start`, and `do_decompress`. It also declares the scratch-memory globals `free_mem_ptr` and `free_mem_end_ptr` plus the compressed payload symbols `input_data` and `input_data_end`.

## Control Flow
The header contains no executable flow, but it defines the call graph boundaries used by `head.S` and `misc.c`: assembly enters `decompress_kernel`, C may call ATAG/DT helpers, and decompression backends report failures through the `error` callback.

## Dependencies
Depends on `<linux/compiler.h>` for `__noreturn` and on basic integer types made available through the surrounding include chain. The declarations are consumed by the compressed boot sources and architecture-specific decompressor code.

## Integration Points
This header is the contract surface that lets the relocatable assembly and the minimal C environment cooperate without pulling in the full kernel headers. It also formalizes the integration points for appended-DTB translation and decompressor backend selection.

## Risks
Because this is a minimal early-boot interface, prototype drift can create subtle ABI mismatches that are hard to diagnose at runtime. The header also assumes the surrounding include order provides fixed-width integer types for `u8`, `uint32_t`, and `size_t`.

## Test/Build Signals
Compiler warnings or link failures are the main build signals if declarations diverge from definitions. Successful assembly-to-C calls and correct payload boundary handling at boot confirm the interface remains synchronized.

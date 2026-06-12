# Research: sources/linux/drivers/firmware/efi/libstub/riscv-stub.c

## Purpose

This file implements RISC-V EFI stub image preparation when the stub is linked with the kernel image. It computes the true text entry offset, relocates the kernel through shared KASLR logic, and synchronizes the instruction cache.

## Important APIs/Data Structures

- `stext_offset()` returns `_start_kernel - _start` so entry can skip the file-only PE/COFF header representation.
- `handle_kernel_image()` computes initialized size, code size, memory size, and reserve size from linker symbols.
- It calls `efi_kaslr_relocate_kernel()` with an EFI RNG seed.
- `efi_icache_sync()` emits `fence.i`.

## Control Flow

The handler derives kernel size from `_start`, `_edata`, `__init_text_end`, and `_end`, initializes output address/size fields, and asks the shared KASLR relocator to choose and copy the image. On failure it logs and clears the image size. After relocation, shared code jumps through `efi_enter_kernel()` using the offset provided here.

## Dependencies

It depends on RISC-V section symbols, EFI KASLR helpers, random seed acquisition, and architecture cache semantics.

## Integration Points

This file implements the `handle_kernel_image()` and `stext_offset()` hooks expected by the generic EFI entry path. It pairs with `riscv.c`, which validates boot hart ID and performs the final jump.

## Risks

Incorrect section symbol assumptions can produce wrong copy sizes or entry offsets. Failing to run `fence.i` after copying executable code can execute stale instructions. KASLR relocation failure must be propagated because the image address/size contract drives later boot.

## Test/Build Signals

Build signals include RISC-V EFI stub builds resolving `_start*` symbols. Runtime validation includes successful EFI boots with and without KASLR, correct hart entry, and no instruction-cache-related early traps.

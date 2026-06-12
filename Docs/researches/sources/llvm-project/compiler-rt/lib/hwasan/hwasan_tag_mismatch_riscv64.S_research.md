# Research: sources/llvm-project/compiler-rt/lib/hwasan/hwasan_tag_mismatch_riscv64.S

## Purpose

`hwasan_tag_mismatch_riscv64.S` implements the RISC-V 64-bit assembly entry point used when an HWASan check stub detects a tag mismatch. It preserves register state in the exact frame shape expected by the C++ mismatch reporter.

## Important APIs and Data Structures

The exported symbol is `__hwasan_tag_mismatch_v2`. The central data structure is the 256-byte stack frame prepared by `__hwasan_check_*`, with saved `ra`, `fp`, `a0`, `a1`, scratch slots, and space for registers `x2` through `x31`.

## Control Flow

The function starts with CFI setup that makes the caller of `__hwasan_check_*` the canonical frame. It saves all registers not already saved by the check stub into fixed stack slots, leaves `x0` unstored, moves the frame address into `x12`, and calls `__hwasan_tag_mismatch4`. The function is a reporting path and is not intended to return.

## Dependencies

The file depends on `sanitizer_asm.h`, RISC-V 64-bit calling conventions, LLVM's RISCV backend-emitted HWASan check frame layout, and the common `__hwasan_tag_mismatch4` reporter.

## Integration Points

LLVM-generated `__hwasan_check_*` symbols branch here after a failed memory tag check. The C++ reporter uses the saved frame to reconstruct register values and produce the final HWASan diagnostic.

## Risks

Any change to frame size, register numbering, save offsets, or CFI annotations must match the backend. Incorrect offsets can make diagnostics misleading or break unwinding. Unlike the AArch64 file, this file only provides the v2 entry and assumes short-tag handling already happened.

## Test/Build Signals

Build signals are successful assembly for `defined(__riscv) && __riscv_xlen == 64`. Runtime signals are correct tag-mismatch reports, no unwinder corruption, and matching behavior between compiler-generated checks and runtime register decoding.

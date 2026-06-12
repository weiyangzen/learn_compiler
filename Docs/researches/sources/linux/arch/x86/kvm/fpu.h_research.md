# Research: sources/linux/arch/x86/kvm/fpu.h

## Purpose

This header provides small, low-level helpers for reading and writing host CPU MMX, SSE, and AVX registers on behalf of KVM while safely owning the kernel FPU state. It is used by emulation code that must snapshot or update vector registers directly.

## Important APIs/data structures

- `typedef ... sse128_t` and `typedef ... avx256_t`: vector storage types used for XMM and YMM register payloads.
- The `sse128_*` accessor macros and `sse128(lo, hi)` constructor: convenience helpers for splitting and reassembling 128-bit SSE values.
- Raw register helpers `_kvm_read_avx_reg()`, `_kvm_write_avx_reg()`, `_kvm_read_sse_reg()`, `_kvm_write_sse_reg()`, `_kvm_read_mmx_reg()`, and `_kvm_write_mmx_reg()`: inline assembly switch tables that move between architectural registers and memory buffers.
- `kvm_fpu_get()` / `kvm_fpu_put()`: wrappers around `fpregs_lock()` / `fpregs_unlock()` with a `switch_fpu_return()` path to ensure current task FPU state is resident and consistent before direct register access.
- Safe public wrappers `kvm_read_avx_reg()`, `kvm_write_avx_reg()`, `kvm_read_sse_reg()`, `kvm_write_sse_reg()`, `kvm_read_mmx_reg()`, and `kvm_write_mmx_reg()`: structured entry points that bracket raw accesses with FPU ownership management.

## Control flow

- Callers should use the public `kvm_read_*` / `kvm_write_*` wrappers, not the underscore-prefixed helpers directly.
- Each wrapper follows the same sequence: acquire FPU ownership with `kvm_fpu_get()`, perform the raw register transfer through the appropriate `_kvm_*` helper, then release ownership with `kvm_fpu_put()`.
- `kvm_fpu_get()` first locks the fpregs state, asserts consistency, and forces a lazy-FPU reload with `switch_fpu_return()` if the current thread still has `TIF_NEED_FPU_LOAD` set.
- The raw helpers select a concrete `xmm`, `ymm`, or `mm` register with a `switch (reg)` and a corresponding `movdqa`, `vmovdqa`, or `movq` instruction. Unsupported register numbers end in `BUG()`.
- 64-bit-only registers (`xmm8-15` / `ymm8-15`) are compiled conditionally under `CONFIG_X86_64`.

## Dependencies

- The header depends on `<asm/fpu/api.h>` for `fpregs_lock()`, `fpregs_unlock()`, `fpregs_assert_state_consistent()`, `switch_fpu_return()`, and thread/FPU state conventions.
- It assumes the wider KVM x86 code will supply valid architectural register indices and call these helpers only in contexts where touching host vector state is legal.

## Integration points

- [`sources/linux/arch/x86/kvm/emulate.c`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/x86/kvm/emulate.c) uses these helpers for MMX, SSE, and AVX instruction emulation and for `FXSAVE`/`FXRSTOR`-adjacent state handling.
- Any KVM code that needs direct host vector register access instead of using the larger xstate save/restore machinery would route through this header.
- Because the helpers expose raw architectural registers, they form a narrow bridge between generic emulator logic and the kernel FPU subsystem.

## Risks

- These helpers manipulate live host CPU vector registers, so incorrect use can corrupt host FPU state or race with kernel FPU ownership rules.
- The raw underscore-prefixed helpers do no locking; calling them without `kvm_fpu_get()` / `kvm_fpu_put()` would be incorrect.
- Register numbers are validated only with `BUG()`, which means misuse is treated as a kernel logic error rather than recoverable input handling.
- The implementation uses inline assembly tied to exact register names and assumes the kernel/toolchain environment matches those encodings, especially for AVX and 64-bit extended registers.

## Test/build signals

- The entire file is header-inline code with architecture-conditional assembly, which makes compile-time configuration (`CONFIG_X86_64`) and assembler support part of correctness.
- `fpregs_assert_state_consistent()` and `BUG()` calls are the main built-in safety signals; there are no softer recovery paths for misuse.
- There are no direct tests in the file. Its validation comes from being a thin, repeatable wrapper around kernel FPU APIs and from its narrow use by emulator paths that already gate feature/mode legality before touching vector registers.

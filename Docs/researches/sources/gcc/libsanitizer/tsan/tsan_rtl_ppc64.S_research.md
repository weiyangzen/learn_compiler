# Research: sources/gcc/libsanitizer/tsan/tsan_rtl_ppc64.S

## Purpose
This file implements PowerPC64 TSan interceptors for `_setjmp`, `setjmp`, and `__sigsetjmp`. Unlike simpler wrappers, it emulates key parts of libc setjmp itself after calling `__tsan_setjmp` so TOC handling and mangled return-state storage remain correct.

## Important APIs/data structures
- The file includes `tsan_ppc_regs.h` for symbolic register numbering.
- `_setjmp` is the primary implementation; `setjmp` branches to it.
- `__sigsetjmp` is implemented separately so the signal-mask flag can be stored into the jump buffer at offset 512.
- The wrappers call hidden `__tsan_setjmp`, then manually write stack pointer, TOC pointer, return address, CR, nonvolatile GPRs/FPRs, vector registers, and VRSAVE into the jump buffer.
- The code handles both ELFv2 and older ABI forms with `.opd` descriptors and explicit TOC reconstruction.

## Control flow
Each entry saves live state, computes both the original and glibc-mangled stack pointer, materializes a valid TOC even when entered from libc, and calls `__tsan_setjmp`. Instead of tail-calling the real libc setjmp, it reconstructs the jump-buffer contents itself so it can restore TOC and LR correctly before returning zero to the caller. `__sigsetjmp` follows the same pattern but preserves and stores the `savesigs` state.

## Dependencies
This file depends on PPC64 ABI details, glibc's stack-pointer mangling slot in `r13`, vector register save conventions, and register-number macros from `tsan_ppc_regs.h`.

## Integration points
The runtime's `__tsan_setjmp` records the stack state, while `tsan_platform_linux.cpp` later reverses PPC64 stack-pointer mangling during longjmp recovery by reading the same thread-local xor key. This file is the PPC-specific front half of that handshake.

## Risks
This is one of the most ABI-sensitive files in the set. It duplicates part of libc setjmp behavior, so any mismatch in jump-buffer layout, TOC handling, register-save coverage, or mangling logic can break normal control flow or TSan report restoration. The dual ABI support for ELFv1/ELFv2 increases maintenance risk.

## Test/build signals
The file contains explicit `_CALL_ELF` branches, OPD handling, Altivec enablement, and large save/restore sequences, all of which are strong build signals that PPC64 support depends on exact toolchain and ABI alignment. Successful runtime testing must cover both plain `_setjmp`/`setjmp` and `__sigsetjmp` behavior to validate the emulation logic.

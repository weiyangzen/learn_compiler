# Research: sources/libunwind/src/ia64/sigsetjmp.S

## Purpose
- This file implements IA-64 `__sigsetjmp`, capturing jump-buffer state and optionally saving the process signal mask for later restoration by `siglongjmp`.
- It extends the plain setjmp behavior with mask-management metadata.

## Important APIs/Data Structures
- The exported symbol is `__sigsetjmp`.
- The jump-buffer layout comes from `jmpbuf.h`, notably `JB_MASK`, `JB_MASK_SAVED`, `JB_SP`, `JB_RP`, and `JB_BSP`.
- The file also references `sigprocmask` to snapshot the current signal mask when the `savemask` argument is nonzero.

## Control Flow
- The routine allocates a frame, tests whether `savemask` is nonzero, optionally calls `sigprocmask(SIG_BLOCK, NULL, &buf[JB_MASK])` to read the current mask, then stores `sp`, `rp`, `bsp`, and the mask-saved flag into the buffer.
- It returns zero in `r8`, following the standard setjmp capture contract.

## Dependencies
- The file depends on `jmpbuf.h`, `sigprocmask`, and IA-64 calling conventions for argument and preserved-register handling.
- It assumes the `sigjmp_buf` layout used by the C side matches the slot numbers encoded here.

## Integration Points
- This is the capture-side partner of `siglongjmp.S`; together they provide signal-mask-preserving nonlocal control transfer for the IA-64 port.
- The saved buffer is also compatible with plain jump restoration paths for the shared `sp`, `rp`, and `bsp` fields.

## Risks
- The optional mask-save path means the file must keep both buffer layout and libc call semantics synchronized with the C wrappers or headers that consume the saved state.
- Any slot mismatch would likely stay latent until a later siglongjmp attempts to restore the mask and backing-store state.

## Test/Build Signals
- The build signal is successful assembly against `jmpbuf.h` and linkage with `sigprocmask`.
- A runtime signal is zero return on capture plus correct later restoration of both control flow and optional signal-mask state.

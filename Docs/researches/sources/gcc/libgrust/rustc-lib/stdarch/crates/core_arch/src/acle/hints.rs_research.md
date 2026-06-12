# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/acle/hints.rs

## Purpose
This module implements ACLE architectural hint intrinsics such as wait-for-event, wait-for-interrupt, send-event, debug, and no-op instructions across ARM and AArch64 targets.

## Important APIs/Data Structures
- Public hint APIs:
  - `__wfi`, `__wfe`, `__sev`, `__sevl`, `__yield`, `__dbg`, `__nop`
- Shared backend intrinsic:
  - `hint(_: i32)` bound to `llvm.aarch64.hint` or `llvm.arm.hint`
- Encoded hint constants:
  - `HINT_NOP`, `HINT_YIELD`, `HINT_WFE`, `HINT_WFI`, `HINT_SEV`, `HINT_SEVL`

## Control Flow
- Most functions are one-line wrappers that pass the corresponding immediate into `hint`.
- `__sevl` is only compiled on ARMv8/AArch64 targets.
- `__dbg` is AArch32-only and uses `rustc_args_required_const(0)` plus a `match` over `imm4 & 0b1111` to emit one of sixteen literal `DBG` assembly forms.
- `__nop` bypasses the shared intrinsic and emits raw `llvm_asm!("NOP")`.

## Dependencies
- Depends on LLVM hint intrinsics and legacy `llvm_asm!`.
- Feature-gated by architecture/version conditions rather than a trait abstraction.

## Integration Points
- Re-exported by `acle/mod.rs` and then by `arm/mod.rs`, making these hints widely available through the ARM intrinsic namespace.
- Likely used by spin loops, low-power paths, and debugger integration code that wants architecture-specific hints without writing inline assembly.

## Risks
- Hint instructions are semantically weak by design; some may compile to NOP-like behavior depending on CPU support.
- `__dbg` masks rather than rejects out-of-range values, so misuse silently aliases to the low 4 bits.
- `llvm_asm!` usage makes the file more sensitive to compiler backend constraints than pure LLVM intrinsic wrappers.

## Test/Build Signals
- There are no local tests or `assert_instr` checks here.
- The strong `#[cfg]` conditions and detailed comments are the main build-time documentation of architectural support boundaries.

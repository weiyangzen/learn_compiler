# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/x86/eflags.rs

## Purpose
This file exposes deprecated intrinsics for reading and writing the x86 EFLAGS/RFLAGS register directly.

## Important APIs/Data Structures
- `__readeflags()` exists in both 32-bit and 64-bit forms, returning `u32` or `u64`.
- `__writeeflags(eflags)` exists in both 32-bit and 64-bit forms and writes flags back.
- There are no custom structs; the register value is represented as an integer.

## Control Flow
- The 32-bit read path uses `pushfd; popl`.
- The 64-bit read path uses `pushfq; popq`.
- The write paths reverse the flow with `pushl/pushq` followed by `popfd/popfq`.
- `#[cfg(target_arch = ...)]` selects the architecture-specific implementation at compile time.

## Dependencies
- `llvm_asm!` is the core implementation mechanism.
- Unit tests rely on `crate::core_arch::x86::*`.
- No feature gating is used beyond target architecture selection.

## Integration Points
- Re-exported by `x86/mod.rs`.
- Hidden from docs and marked with `#[rustc_deprecated(... use inline assembly instead)]`, so this file mostly exists for compatibility with older intrinsic consumers.

## Risks
- Direct flags writes can alter process execution semantics beyond this module.
- The APIs are deprecated and implemented with legacy `llvm_asm!`, so they are maintenance liabilities.
- Any caller that writes modified values rather than round-tripping an existing one can break control flags, interrupt state expectations, or arithmetic behavior.

## Test/Build Signals
- A single unit test performs a round trip: read flags, write them back unchanged, read again, and compare.
- There are no `assert_instr` checks, so validation is behavioral only.

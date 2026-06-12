# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/acle/registers/aarch32.rs

## Purpose
This file is the AArch32-specific register marker definition layer for ACLE system-register access. In its current state it declares `APSR` but intentionally avoids enabling its read intrinsic because of a documented compatibility problem.

## Important APIs/Data Structures
- `pub struct APSR;` is the only register marker defined here.
- The commented-out `rsr!(APSR);` shows the intended read implementation path.

## Control Flow
- There is no executable logic because the only macro invocation is commented out.
- The comments explain that exposing `APSR` broke Rust on the Game Boy Advance and must remain disabled until CPU-state handling improves.

## Dependencies
- Would depend on the `rsr!` macro from `registers/mod.rs` if enabled.
- Depends on the shared sealed register traits conceptually, but no trait impl is emitted today.

## Integration Points
- Re-exported by `registers/mod.rs` for non-AArch64 targets, but currently contributes only a marker type, not a usable accessor.
- The explicit issue reference ties this file to a broader stdarch/Rust CPU-state correctness discussion.

## Risks
- The main risk is accidental re-enablement without solving the underlying state-management issue.
- Because the type is present but unreadable, consumers may assume fuller support than actually exists.

## Test/Build Signals
- The code comment referencing stdarch issue `#702` is the critical signal here.
- The lack of active macro expansion is itself a build-time safety measure.

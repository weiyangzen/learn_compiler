# Research: sources/llvm-project/compiler-rt/lib/builtins/aarch64/arm_apple_sme_abi.s

## Purpose
Provides Apple-flavored AArch64 SME ABI support routines for saving/restoring TPIDR2-backed ZA state, disabling ZA, and querying SME state.

## Important APIs/Data Structures
Exports `__arm_tpidr2_save`, `__arm_za_disable`, `__arm_tpidr2_restore`, and `__arm_sme_state`, with private `do_abort`. It uses Apple/Mach-O symbol handling through `assembly.h`, SME2 instructions, `SVCR`, `TPIDR2_EL0`, and ZA slice load/store instructions.

## Control Flow
The save/restore functions validate reserved TPIDR2 block fields, skip null buffers or zero slice counts, and loop over ZA slices using `str za[w15,0]` or `ldr za[w15,0]`. `__arm_za_disable` saves lazy state if needed, clears `TPIDR2_EL0`, and stops ZA. Abort paths branch to a helper that disables streaming mode before calling `abort`.

## Dependencies
Includes `../assembly.h`, selects `.arch armv8-a+sme2`, and depends on Apple platform behavior for SME state exposure and abort linkage.

## Integration Points
Integrated on Apple targets needing SME ABI helper symbols; it parallels the generic `sme-abi.S` routines with a narrower platform-specific surface.

## Risks
Risks mirror SME state-management hazards: reserved-field validation must match ABI layout, slice loops depend on current vector granule, and Apple-specific symbol/architecture assumptions can break non-Apple builds if selected incorrectly.

## Test/Build Signals
Build signals are Apple AArch64 SME assembler support and successful linkage of `abort`. ABI tests should exercise save/restore, reserved-field aborts, no-op null cases, and `__arm_sme_state` result bits.

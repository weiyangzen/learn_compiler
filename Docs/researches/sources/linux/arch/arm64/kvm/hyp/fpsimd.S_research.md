# Research: sources/linux/arch/arm64/kvm/hyp/fpsimd.S

## Purpose
This assembly file provides the minimal hyp-callable save and restore primitives for guest FPSIMD and SVE register state.

## Important APIs/Data Structures
- Exported symbols are `__fpsimd_save_state`, `__fpsimd_restore_state`, `__sve_restore_state`, and `__sve_save_state`.
- The code relies entirely on architecture macros such as `fpsimd_save`, `fpsimd_restore`, `sve_load`, and `sve_save`.

## Control Flow
- Each symbol is a thin wrapper: load required constant arguments if needed, invoke the appropriate macro, and return.
- The SVE helpers force the macro parameter indicating the single active register bank before calling the shared save/load logic.

## Dependencies
- Depends on `asm/fpsimdmacros.h` for the actual register spill/fill sequences.
- The data layout must match `struct user_fpsimd_state`/KVM SVE storage expected by higher-level hyp code.

## Integration Points
- `hyp/include/hyp/switch.h` calls these helpers during lazy FP/SVE switching.
- Host-side coordination in `arch/arm64/kvm/fpsimd.c` relies on this file for the actual EL2 register transfers.

## Risks
- Layout mismatches between these assembly macros and the C-side state buffers would corrupt vector state.
- There is no local validation; misuse is caught only by broken guest FP/SVE behavior.

## Test/Build Signals
- Build-time signal is successful macro expansion and linking into hyp objects.
- Functional coverage comes indirectly from guest FP/SVE save-restore paths and nested SVE execution tests.

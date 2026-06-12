# Research: sources/linux/arch/arm64/kvm/hyp/vhe/timer-sr.c

## Purpose
This file provides the VHE helper that programs the guest virtual counter offset register.

## Important APIs/Data Structures
- `__kvm_timer_set_cntvoff(u64 cntvoff)`: writes `cntvoff_el2`.

## Control Flow
- The function is a single write to the architectural register and has no branching or state management of its own.

## Dependencies
- Depends on `<asm/kvm_hyp.h>` for hyp-side register helpers/macros.

## Integration Points
- Used by timer virtualization code in the VHE hyp path when the guest counter offset must be updated.
- Built into the VHE object list via `hyp/vhe/Makefile`.

## Risks
- The file is trivial; the real risk is architectural misuse by callers rather than local logic.

## Test/Build Signals
- The function’s existence is primarily a linkage/build signal for the VHE timer path.

# Research: sources/linux/arch/arm64/kvm/hyp/include/hyp/debug-sr.h

## Purpose
This header implements inline save/restore of architectural debug register state when switching between host and guest contexts at hyp.

## Important APIs/Data Structures
- Macro families `save_debug` and `restore_debug` spill or refill breakpoint/watchpoint register banks.
- `__vcpu_debug_regs()` selects whether the active guest-side debug state lives in `vcpu_debug_state` or `external_debug_state`.
- Main helpers are `__debug_save_state()`, `__debug_restore_state()`, `__debug_switch_to_guest_common()`, and `__debug_switch_to_host_common()`.

## Control Flow
- The helper first checks whether debug regs are in use for this vCPU.
- On guest entry it saves host debug state to per-CPU host storage and restores the chosen guest debug state into hardware.
- On guest exit it reverses the process and restores the host debug context.
- MDCCINT_EL1 is treated as part of the switched debug state alongside BCR/BVR/WCR/WVR arrays.

## Dependencies
- Depends on host per-CPU bookkeeping from `host_data_ptr(...)`, KVM debug-owner enums, and debug monitor sysregs.
- Includes `asm/kvm_asm.h`, `asm/kvm_hyp.h`, and `asm/kvm_mmu.h`.

## Integration Points
- `hyp/nvhe/debug-sr.c` wraps these common helpers with extra nVHE-specific SPE/TRBE/BRBE buffer handling.
- World-switch code invokes these helpers as part of host/guest debug context transitions.

## Risks
- Wrong debug-owner selection can swap in the wrong breakpoint/watchpoint bank.
- The unrolled save/restore macros depend on accurate host-reported BRP/WRP counts.

## Test/Build Signals
- `WARN_ON_ONCE(1)` fires if debug ownership is unexpectedly `FREE`.
- Functional coverage depends on guest debug, hardware breakpoint/watchpoint, and host debug coexistence scenarios.

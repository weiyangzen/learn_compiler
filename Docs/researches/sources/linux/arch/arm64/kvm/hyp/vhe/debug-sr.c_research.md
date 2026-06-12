# Research: sources/linux/arch/arm64/kvm/hyp/vhe/debug-sr.c

## Purpose
This file provides the VHE-specific wrappers for switching debug state between host and guest during world switches.

## Important APIs/Data Structures
- `__debug_switch_to_guest(struct kvm_vcpu *vcpu)`
- `__debug_switch_to_host(struct kvm_vcpu *vcpu)`
- Both delegate to common helpers from `hyp/debug-sr.h`.

## Control Flow
- `__debug_switch_to_guest()` calls `__debug_switch_to_guest_common(vcpu)`.
- `__debug_switch_to_host()` calls `__debug_switch_to_host_common(vcpu)`.
- There is no extra VHE-local logic beyond wiring the common implementation into the VHE build.

## Dependencies
- Common debug save/restore logic from `<hyp/debug-sr.h>`.
- VCPU definitions from `<linux/kvm_host.h>`.
- Hyp context helpers from `<asm/kvm_hyp.h>`.

## Integration Points
- Called from `hyp/vhe/switch.c` during guest entry and host return.
- Exists so the VHE build has concrete symbols for debug-state switching without duplicating the common implementation.

## Risks
- The file is intentionally thin, so its main risk is integration drift if common debug helpers change signature or assumptions.

## Test/Build Signals
- Successful compilation/linking is the main signal here; the file’s value is providing symbol glue into the VHE object set.

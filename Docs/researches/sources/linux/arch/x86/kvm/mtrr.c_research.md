# Research: sources/linux/arch/x86/kvm/mtrr.c

## Purpose
`mtrr.c` implements KVM’s virtual MTRR MSR handling for x86 guests. It maps guest MTRR MSR numbers to per-vCPU state, validates writes, and answers reads including the synthetic `MSR_MTRRcap` capability value.

## Important APIs/data structures
- `find_mtrr()` maps an MSR number to a field inside `vcpu->arch.mtrr_state` (`var[]`, `fixed_64k`, `fixed_16k[]`, `fixed_4k[]`, or `deftype`).
- `valid_mtrr_type()` validates cache type encodings.
- `kvm_mtrr_valid()` validates data written to fixed, variable, and default-type MTRRs, including reserved GPA bits from `kvm_vcpu_reserved_gpa_bits_raw()`.
- Public entry points: `kvm_mtrr_set_msr()` and `kvm_mtrr_get_msr()`.

## Control flow
- Reads call `kvm_mtrr_get_msr()`: `MSR_MTRRcap` is synthesized directly, other MSRs are resolved via `find_mtrr()` and returned if present.
- Writes call `kvm_mtrr_set_msr()`: unknown MSRs fail, invalid values fail, otherwise the selected state field is updated.
- Validation differs by MTRR class: default type checks global control bits and type, fixed ranges validate eight packed cache types, and variable ranges validate base type plus reserved address bits or mask bits.

## Dependencies
- Uses `asm/mtrr.h` MSR definitions and KVM/x86 helpers from `cpuid.h` and `x86.h`.
- Depends on per-vCPU `mtrr_state` layout in core KVM structures.

## Integration points
- Invoked from the broader x86 MSR read/write dispatch for guest accesses to MTRR-related MSRs.
- Its state influences guest-visible memory-type modeling elsewhere in KVM/vendor code, but this file itself only stores and validates values.

## Risks
- The implementation is intentionally narrow; unsupported MTRR features such as SMRR remain absent from the synthetic capability.
- Validation depends on reserved GPA-bit computation; if that helper changes semantics, accepted variable MTRR encodings change too.

## Test/build signals
- `WARN_ON_ONCE` protects the assumption that “variable MTRR” validation is only reached for in-range base/mask MSRs.
- Simple success/failure return conventions (`0` vs. `1`) match the surrounding KVM MSR emulation style.

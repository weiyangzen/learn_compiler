# Research: sources/linux/arch/x86/kernel/cpu/bhyve.c

## Purpose
This file adds x86 guest detection and lightweight enlightenment hooks for the FreeBSD Bhyve hypervisor. It identifies the Bhyve CPUID space, exposes feature probing, and registers x2APIC/MSI extended-destination behavior with the generic hypervisor framework.

## Important APIs/Data Structures
- Detection state: `bhyve_cpuid_base`, `bhyve_cpuid_max`.
- `bhyve_detect()`: hypervisor signature probe using `"bhyve bhyve "`.
- `bhyve_features()`: reads the Bhyve feature leaf when available.
- `bhyve_ext_dest_id()`: reports MSI extended destination-ID support.
- `bhyve_x2apic_available()`: always returns true once Bhyve is detected.
- `const struct hypervisor_x86 x86_hyper_bhyve`: hypervisor descriptor.

## Control Flow
Hypervisor detection calls `bhyve_detect()`. It first checks `X86_FEATURE_HYPERVISOR`, then looks for the Bhyve signature with `cpuid_base_hypervisor()`. If found, it records the hypervisor leaf range and returns the maximum supported leaf. Later, generic hypervisor code uses `x86_hyper_bhyve` to query x2APIC availability and MSI extended destination-ID support through `bhyve_x2apic_available()` and `bhyve_ext_dest_id()`, while platform init itself is a no-op via `x86_init_noop`.

## Dependencies
- x86 CPUID helpers and hypervisor framework definitions.
- Generic processor feature detection.

## Integration Points
- Registered into x86 hypervisor detection via `x86_hyper_bhyve`.
- Influences MSI routing and APIC capability decisions for Bhyve guests.

## Risks
- The code trusts Bhyve CPUID feature advertisement. If a hypervisor advertises support incorrectly, the guest may enable features that do not work as promised.
- `bhyve_x2apic_available()` unconditionally returns true once Bhyve is selected, so correctness depends on the hypervisor contract rather than guest-side verification.

## Test/Build Signals
- Built when `CONFIG_BHYVE_GUEST` is enabled.
- Runtime signals are successful Bhyve signature detection and correct guest behavior around x2APIC and MSI extended destination IDs.

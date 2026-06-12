# Research: sources/linux/arch/arm64/hyperv/mshyperv.c

## Purpose
This file contains the arm64 Hyper-V platform detection and early initialization logic. It decides whether the kernel is running under Hyper-V, establishes the guest identity, retrieves host-advertised feature bits, and wires arm64 into the generic Hyper-V common layer.

## Important APIs/Data Structures
- Exported interfaces are `hv_get_hypervisor_version` and `hv_is_hyperv_initialized`.
- Internal state is the `hyperv_initialized` boolean.
- Detection helpers are `hyperv_detect_via_acpi` and `hyperv_detect_via_smccc`.
- Initialization happens in `hyperv_init`, registered with `early_initcall`.

## Control Flow
- `hv_get_hypervisor_version` is a thin wrapper around `hv_get_vpreg_128`.
- `hyperv_detect_via_acpi` checks FADT revision and the `hypervisor_id` string for `"MsHyperV"` when ACPI is enabled.
- `hyperv_detect_via_smccc` uses the SMCCC hypervisor UUID discovery path as an alternate detection mechanism.
- `hyperv_init` exits early with success on non-Hyper-V systems, otherwise it sets the guest OS ID VP register, fetches Hyper-V privileges/features/hints, initializes common Hyper-V state, sets up a CPU hotplug state for per-CPU init/die hooks, optionally fetches the partition ID, records the VTL, performs late init, and finally marks the subsystem initialized.

## Dependencies
- Uses ACPI, SMCCC, CPU hotplug, Linux version encoding, and generic Hyper-V common-layer helpers declared in `asm/mshyperv.h`.
- Depends on `hv_set_vpreg`, `hv_get_vpreg_128`, and related helpers from `hv_core.c`.

## Integration Points
- Bridges arm64-specific detection into the generic Hyper-V common initialization (`hv_common_init`, `hv_common_cpu_init`, `ms_hyperv_late_init`, and related globals).
- Makes the rest of the kernel aware of Hyper-V availability through `hv_is_hyperv_initialized`.
- Participates very early in boot by using `early_initcall`.

## Risks
- Detection intentionally uses two mechanisms; a future environment that partially emulates one but not the other could produce surprising behavior.
- The code treats non-Hyper-V environments as a no-op success, which is correct for multi-platform kernels but can hide configuration mistakes during testing.
- Feature bits are stored into shared global `ms_hyperv` state, so changes in the Hyper-V register layout would have broad impact.

## Test/Build Signals
- Build-time signals include successful linkage against generic Hyper-V common routines and arm64 SMCCC helpers.
- Runtime validation requires booting both on Hyper-V and on non-Hyper-V platforms to confirm detection and no-op behavior.
- The `pr_info` feature log and VTL log are observable runtime signals that initialization reached the expected stages.

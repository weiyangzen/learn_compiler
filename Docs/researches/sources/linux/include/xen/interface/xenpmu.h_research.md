# Research: sources/linux/include/xen/interface/xenpmu.h

## Purpose
`xenpmu.h` defines the Xen virtual PMU ABI used to configure PMU virtualization modes/features and share PMU interrupt data between Xen and PV/PVH guests.

## Important APIs/data structures
- `XENPMU_mode_get`, `mode_set`, `feature_get`, `feature_set`, `init`, `finish`, `lvtpc_set`, and `flush` are `HYPERVISOR_xenpmu_op` commands.
- `struct xen_pmu_params` carries version, value, target VCPU, and padding.
- Modes include `XENPMU_MODE_OFF`, `SELF`, `HV`, and `ALL`.
- `XENPMU_FEATURE_INTEL_BTS` advertises Intel branch trace store support.
- `struct xen_pmu_data` contains interrupted VCPU/PCPU/domain identity plus architecture-specific `xen_pmu_arch`.

## Control flow
Guests or privileged domains query version/mode, request a PMU mode or feature set, initialize shared PMU data, and receive PMU interrupts. Xen fills `xen_pmu_data` during interrupts and signals the relevant VCPU, after which the guest consumes architecture-specific PMU state.

## Dependencies
The header includes `xen.h` and depends on architecture-provided `struct xen_pmu_arch`. It also relies on `DOMID_SELF` and privileged-domain concepts for mode interpretation.

## Integration points
Linux perf/Xen PMU code uses this ABI to expose guest profiling and, for Dom0 in broader modes, hypervisor or other-domain profiling.

## Risks
Mode selection affects isolation: `XENPMU_MODE_ALL` is privileged and can expose other domains. Architecture-specific fields can be writable by both Xen and guest, so synchronization must follow PMU implementation rules.

## Test/build signals
Build coverage comes from Xen perf support. Runtime signals include successful PMU init/finish operations, PMU interrupts carrying `xen_pmu_data`, and perf events producing samples in the selected Xen PMU mode.

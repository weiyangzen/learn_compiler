# Research: sources/linux/drivers/ptp/ptp_kvm_arm.c

## Purpose

This file provides the ARM architecture hooks used by the common KVM virtual PTP clock driver. It verifies that the KVM hypervisor offers the PTP SMCCC service and delegates guest clock reads to the architecture cross-timestamp helper.

## Important APIs/Data Structures

- `kvm_arch_ptp_init()` checks `kvm_arm_hyp_service_available(ARM_SMCCC_KVM_FUNC_PTP)` and reports `-EOPNOTSUPP` when the hypervisor service is unavailable.
- `kvm_arch_ptp_exit()` is a no-op because this backend does not allocate persistent per-architecture state.
- `kvm_arch_ptp_get_clock()` calls `kvm_arch_ptp_get_crosststamp(NULL, ts, NULL)` to obtain the wall-clock value.
- The file relies on `linux/ptp_kvm.h` for the common architecture hook declarations.

## Control Flow

- During common `ptp_kvm` module initialization, `kvm_arch_ptp_init()` is called first; failure prevents PTP clock registration.
- Runtime `gettime64` requests from the common driver enter `kvm_arch_ptp_get_clock()`, which reuses the ARM cross-timestamp path.
- Exit has no teardown work and simply returns.

## Dependencies

- ARM SMCCC definitions from `linux/arm-smccc.h`.
- ARM KVM hypervisor service discovery from `asm/hypervisor.h`.
- ARM architectural timer support from `asm/arch_timer.h`.
- The common KVM PTP driver in `ptp_kvm_common.c`, which supplies the PTP clock registration and operation callbacks.

## Integration Points

- Integrates only through the architecture hook interface consumed by `ptp_kvm_common.c`.
- Depends on the hypervisor advertising `ARM_SMCCC_KVM_FUNC_PTP`; otherwise the common driver treats the clock as unsupported.
- Shares the cross-timestamp contract with architecture code outside this file via `kvm_arch_ptp_get_crosststamp()`.

## Risks

- The implementation assumes the hypervisor service availability check is sufficient before later cross-timestamp calls.
- Because `get_clock()` is implemented by calling the cross-timestamp helper with null optional outputs, regressions in the cross-timestamp helper affect simple time reads too.
- There is no local fallback if SMCCC service availability changes after initialization.

## Test/Build Signals

- Build signal: this file is architecture-specific and requires ARM KVM/SMCCC headers plus the common KVM PTP module.
- Initialization signal: on unsupported hypervisors `ptp_kvm` should fail cleanly with `-EOPNOTSUPP`.
- Runtime signal: `/dev/ptpN` for the KVM virtual PTP clock should provide read-only time and cross-timestamps when the SMCCC service is present.

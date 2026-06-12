# Research: sources/linux/tools/testing/selftests/kvm/steal_time.c

## Purpose
This cross-architecture selftest validates KVM paravirtualized steal-time accounting. It confirms each vCPU can configure or discover a steal-time shared page, observes stable status fields, and sees stolen time increase when the host deliberately preempts the vCPU.

## Important APIs/data structures
Common globals are `NR_VCPUS`, `ST_GPA_BASE`, `st_gva[]`, and `guest_stolen_time[]`. Architecture-specific sections define the shared structure and setup path: x86 uses `struct kvm_steal_time` and `MSR_KVM_STEAL_TIME`; arm64 uses SMCCC PV time and `KVM_ARM_VCPU_PVTIME_IPA`; RISC-V uses SBI STA shared memory and `KVM_REG_RISCV_SBI_STA`; LoongArch uses CPUCFG/PVTIME device attributes and a local `struct kvm_steal_time`.

## Control flow
`main()` pins the process and helper thread to CPU 0, creates four vCPUs, maps a shared steal-time region at `ST_GPA_BASE`, requires architecture support, checks UAPI validation, and then loops over vCPUs. For each vCPU, it initializes the architecture-specific steal-time page, runs once for guest setup, runs again to capture baseline stolen time, then starts a busy host thread with the same CPU affinity to consume time. After enough run delay accumulates, it runs the guest again and asserts stolen time increased by at least the measured delay.

## Dependencies
The test depends on KVM paravirtual steal-time support for the build architecture, CPU affinity APIs, pthreads, time helpers such as `get_run_delay()` and `MIN_RUN_DELAY_NS`, ucall synchronization, and architecture-specific headers or SBI helpers.

## Integration points
It bridges host scheduling delay with guest-visible paravirtual accounting. Each architecture's setup uses the normal KVM UAPI for configuring the shared steal-time page, while the guest checks the corresponding in-guest discovery mechanism and status fields.

## Risks
The test assumes CPU 0 is available to the process; restricted affinity environments may reduce reliability. Timing depends on scheduler behavior and `get_run_delay()` granularity. Architecture support and UAPI validation differ substantially, so failures are often architecture-specific.

## Test/build signals
The plan contains one result per vCPU. `-v` or `--verbose` prints per-vCPU steal-time structures. Skips occur when the architecture-specific support probe fails.

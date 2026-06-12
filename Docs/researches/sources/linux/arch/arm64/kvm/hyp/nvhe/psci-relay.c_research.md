# Research: sources/linux/arch/arm64/kvm/hyp/nvhe/psci-relay.c

## Purpose
This file intercepts host PSCI SMC calls at EL2 and decides whether to forward them directly to firmware or to rewrite CPU boot/suspend entry points so resumed CPUs re-enter through the nVHE initialization path first.

## Important APIs/data structures
- `kvm_host_psci_config` is a host-populated, read-mostly description of PSCI versioning and legacy 0.1 function IDs.
- Per-CPU `cpu_on_args` and `suspend_args` hold boot target `pc`/`r0` values across PSCI-managed power transitions.
- `psci_cpu_on()`, `psci_cpu_suspend()`, and `psci_system_suspend()` are the main relay helpers.
- `__kvm_host_psci_cpu_on_entry()` and `__kvm_host_psci_cpu_resume_entry()` are post-firmware entry stubs that hand control back to the host through `__host_enter`.
- `kvm_host_psci_handler()` is the top-level dispatcher used by trapped SMC handling.

## Control flow
- `kvm_host_psci_handler()` selects a PSCI 0.1, 0.2, or 1.x handler based on the configured firmware version and rejects non-PSCI function IDs.
- Forwardable calls invoke `psci_forward()`/`psci_call()` unchanged.
- `CPU_ON` resolves MPIDR to a logical CPU using `hyp-smp.c`, stores boot arguments under a per-CPU lock, and asks firmware to start the target CPU at `kvm_hyp_cpu_entry`.
- Suspend flows stash resume arguments and ask firmware to resume at `kvm_hyp_cpu_resume`, which reinitializes EL2 state before eventually returning to the host entry point.

## Dependencies
- Uses SMCCC helpers for all firmware interactions and the host context ABI from `asm/kvm_asm.h`.
- Depends on per-CPU init parameters and CPU boot entry symbols defined in `hyp-init.S`.
- Uses `cpu_logical_map()` from `hyp-smp.c` to validate target CPUs against the set vetted during KVM initialization.

## Integration points
- `hyp-main.c` calls `kvm_host_psci_handler()` before FF-A or raw SMC forwarding.
- The CPU_ON/RESUME entry symbols integrate the PSCI path with the rest of the EL2 bring-up code so secondaries always rebuild the expected hyp execution environment.

## Risks
- The relay only supports CPUs known at KVM initialization; firmware requests for later hotplugged CPUs are intentionally rejected.
- Boot-argument locking is minimal and per-CPU; incorrect use would race repeated `CPU_ON` requests or clobber suspend state.
- The file trusts firmware to eventually land on the provided EL2 entry points after power transitions.

## Test/build signals
- PSCI version branching and explicit handling of legacy 0.1 IDs are the main compatibility signals.
- Return registers x0-x3 are always normalized by `kvm_host_psci_handler()`, which is a visible ABI guarantee to the host side.

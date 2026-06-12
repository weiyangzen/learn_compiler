# Research: sources/linux/arch/riscv/kvm/vcpu_sbi_pmu.c

## Purpose
Exposes the SBI PMU extension by translating guest SBI calls into the lower-level PMU backend implemented in `vcpu_pmu.c`.

## Important APIs/data structures
- `kvm_sbi_ext_pmu_handler()`: dispatches SBI PMU function IDs.
- `kvm_sbi_ext_pmu_probe()`: reports availability based on `kvpmu->init_done`.
- `vcpu_sbi_ext_pmu`: extension descriptor.

## Control flow
- Handler first rejects calls if the PMU backend was not initialized.
- Each SBI PMU function ID maps to a single backend helper for counter count/info, configuration, start/stop, firmware reads, snapshot shmem setup, or event-info querying.
- RV32 combines split arguments before forwarding 64-bit values.
- Unsupported function IDs return `SBI_ERR_NOT_SUPPORTED`.

## Dependencies
- Strongly coupled to [`vcpu_pmu.c`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/riscv/kvm/vcpu_pmu.c).
- Uses SBI PMU IDs and KVM guest register context.

## Integration points
- Registered through the central SBI dispatcher; this is the guest-facing PMU ABI surface.
- Probe result affects whether the BASE extension reports PMU support.

## Risks
- Backend helper contracts are trusted directly; argument packing bugs on RV32 would corrupt counter values or event selectors.
- PMU availability is binary at probe time and does not model partial feature availability.

## Test/build signals
- Optional build gating by `CONFIG_RISCV_PMU_SBI` is handled in the registry file.
- Runtime validation is guest SBI PMU enumeration and expected counter behavior via the backend.

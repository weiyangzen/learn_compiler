# Research: sources/linux/arch/riscv/kvm/vcpu_sbi_sta.c

## Purpose
Implements the SBI Steal-Time Accounting extension and exposes state registers for the shared-memory GPA used by that extension.

## Important APIs/data structures
- `kvm_riscv_vcpu_record_steal_time()`: updates the guest-visible `sbi_sta_struct` in shared memory.
- `kvm_sbi_sta_steal_time_set_shmem()`: validates and installs the guest shared-memory region.
- State hooks `kvm_sbi_ext_sta_get_reg()` / `..._set_reg()` and reset helper.
- `vcpu_sbi_ext_sta`: extension descriptor with state-register subtype `KVM_REG_RISCV_SBI_STA`.

## Control flow
- Reset sets shared memory to `INVALID_GPA` and clears `last_steal`.
- Guest `STEAL_TIME_SET_SHMEM` validates flags, 64-byte alignment, and guest writability by zero-initializing the structure in guest memory.
- Runtime recording reads and updates the `sequence` and `steal` fields in a seqlock-like pattern, then dirties the guest page.
- ONE_REG state access only exposes the low/high shared-memory GPA fields.

## Dependencies
- Requires scheduler delay accounting via `current->sched_info.run_delay` and `sched_info_on()`.
- Uses guest GPA translation and user-memory style accessors (`get_user`/`put_user`) on the HVA returned by KVM.

## Integration points
- Extension probe returns enabled only when scheduler accounting is available.
- vCPU scheduling paths can call `kvm_riscv_vcpu_record_steal_time()` to keep the guest structure current.

## Risks
- HVA-based direct access assumes the target shared structure remains within one page due to enforced alignment and struct size.
- Failures in guest mapping cause the feature to self-disable by clearing `shmem`.
- Consistency relies on the sequence protocol being interpreted correctly by the guest.

## Test/build signals
- Runtime signal is successful probe and observable guest steal-time updates in the shared-memory structure.
- Save/restore signal is working ONE_REG exposure of the configured GPA.

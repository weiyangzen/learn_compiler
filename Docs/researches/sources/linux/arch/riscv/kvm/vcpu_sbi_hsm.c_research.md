# Research: sources/linux/arch/riscv/kvm/vcpu_sbi_hsm.c

## Purpose
Implements the SBI Hart State Management extension for starting, stopping, querying, and suspending virtual harts.

## Important APIs/data structures
- `kvm_sbi_hsm_vcpu_start()`, `..._stop()`, `..._get_status()`: hart lifecycle helpers.
- `kvm_sbi_ext_hsm_handler()`: SBI function dispatcher.
- `vcpu_sbi_ext_hsm`: extension descriptor.

## Control flow
- `HART_START` resolves target vCPU by ID, requires it to be stopped, programs reset PC/argument state, and powers it on.
- `HART_STOP` powers off the calling vCPU if it is currently running.
- `HART_STATUS` reports stopped, suspended, or started based on vCPU mp-state and blocking stats.
- `HART_SUSPEND` only supports the default retentive suspend path and maps it to `kvm_riscv_vcpu_wfi()`.

## Dependencies
- Uses mp-state locking and helpers such as `__kvm_riscv_vcpu_power_on/off()` and `kvm_riscv_vcpu_sbi_request_reset()`.
- Depends on KVM’s vCPU lookup and scheduling/blocking state.

## Integration points
- Guest SMP boot paths rely on `HART_START`.
- Suspend maps into KVM wait-for-interrupt behavior rather than a full userspace exit.

## Risks
- Start/stop races are controlled with `mp_state_lock`; missing lock coverage would produce invalid hart state transitions.
- Status relies partly on `stat.generic.blocking`, which is a heuristic representation of suspension rather than a separate architectural state machine.

## Test/build signals
- Build signal is unconditional descriptor export.
- Runtime signals are guest secondary CPU bring-up, successful hart stop, and correct status codes returned to guest firmware/kernel.

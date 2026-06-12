# Research: sources/linux/arch/riscv/kvm/vcpu_sbi_replace.c

## Purpose
Provides in-kernel implementations for SBI TIME, IPI, RFENCE, and SRST extensions that replace or supersede legacy SBI v0.1 behavior.

## Important APIs/data structures
- `kvm_sbi_ext_time_handler()`, `..._ipi_handler()`, `..._rfence_handler()`, `..._srst_handler()`.
- Descriptors `vcpu_sbi_ext_time`, `vcpu_sbi_ext_ipi`, `vcpu_sbi_ext_rfence`, `vcpu_sbi_ext_srst`.

## Control flow
- TIME only accepts `SET_TIMER`, increments the PMU firmware event, and schedules the guest timer.
- IPI iterates target vCPUs from `hmask`/`hbase`, injects `IRQ_VS_SOFT`, and records sent/received firmware PMU events.
- RFENCE interprets remote fence variants and calls the matching KVM hfence/i-cache helper, using current VMID where needed; nested-virtualization-specific HFENCE calls are rejected.
- SRST converts shutdown/reboot requests into `KVM_EXIT_SYSTEM_EVENT` via the common reset helper and exits to userspace.

## Dependencies
- Timer backend in `vcpu_timer.c`, PMU firmware event accounting in `vcpu_pmu.c`, and KVM interrupt/TLB fence helpers.
- VMID readout from `kvm->arch.vmid`.

## Integration points
- Normal SBI guest kernels use these modern extensions instead of SBI v0.1 calls.
- SRST connects directly to userspace lifecycle handling through `KVM_EXIT_SYSTEM_EVENT`.

## Risks
- IPI mask validation is partial and tied to XLEN-sized masks.
- RFENCE support is intentionally incomplete without nested virtualization; guests relying on unsupported fence types get `NOT_SUPPORTED`.
- Timer path correctness depends on the timer backend and on PMU accounting remaining non-fatal even when profiling resources are missing.

## Test/build signals
- Build signal is unconditional descriptor export.
- Runtime signals include timer programming, virtual software interrupt delivery, remote fence execution, and userspace reset/shutdown exits.

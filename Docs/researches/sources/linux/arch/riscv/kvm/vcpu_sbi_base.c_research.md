# Research: sources/linux/arch/riscv/kvm/vcpu_sbi_base.c

## Purpose
Implements the mandatory SBI BASE extension for KVM guests, covering spec/implementation identification and extension probing.

## Important APIs/data structures
- `kvm_sbi_ext_base_handler()`: handles `GET_SPEC_VERSION`, `GET_IMP_ID`, `GET_IMP_VERSION`, `PROBE_EXT`, and machine ID queries.
- `vcpu_sbi_ext_base`: extension descriptor exported to the central SBI registry.

## Control flow
- Dispatch is driven by guest `a6`.
- Most commands return immediately with a scalar in `retdata->out_val`.
- `PROBE_EXT` has a special path: experimental/vendor ranges are forwarded to userspace, while normal IDs are resolved in-kernel with `kvm_vcpu_sbi_find_ext()` and optional `probe()` callbacks.

## Dependencies
- Uses Linux `LINUX_VERSION_CODE` as implementation version.
- Depends on the extension registry exposed by [`vcpu_sbi.c`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/riscv/kvm/vcpu_sbi.c).

## Integration points
- Mandatory SBI entry for guest boot firmware and kernels probing the hypervisor SBI surface.
- For vendor/experimental IDs it intentionally routes control to userspace instead of hard-coding behavior.

## Risks
- Probe semantics define guest-visible feature discovery; returning the wrong value misconfigures guest SBI clients.
- Using kernel version as SBI implementation version is simple but ties ABI reporting to host kernel numbering.

## Test/build signals
- Build signal is registration of `vcpu_sbi_ext_base`.
- Runtime signal is guest boot/probe code successfully querying SBI version, implementation ID, and extension availability.

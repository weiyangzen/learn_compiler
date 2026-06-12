# Research: sources/linux/arch/x86/kernel/cpu/sgx/Makefile

## Purpose
This Makefile defines the SGX object composition for x86, separating the base native SGX driver from the optional KVM virtualization support.

## Important APIs/data structures
- Always-built objects: `driver.o`, `encl.o`, `ioctl.o`, `main.o`
- Optional object: `virt.o` under `CONFIG_X86_SGX_KVM`

## Control flow
There is no runtime flow. Kbuild includes the listed object files into the SGX subsystem according to configuration.

## Dependencies
- Kbuild and the `CONFIG_X86_SGX_KVM` Kconfig symbol.

## Integration points
- Controls whether `/dev/sgx_enclave`, backing EPC management, enclave ioctls, and optional `/dev/sgx_vepc` virtualization support are present in the final kernel.

## Risks
- Omitting an object here can silently remove a major SGX capability.
- The split between base and KVM support is coarse; shared exported SGX symbols must stay aligned with this linkage boundary.

## Test/build signals
- Build output should include `virt.o` only when KVM SGX support is configured.
- Link-time failures would surface if exported symbols and object selection diverge.

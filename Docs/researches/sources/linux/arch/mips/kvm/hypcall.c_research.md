# Research: sources/linux/arch/mips/kvm/hypcall.c

## Purpose
This file is the MIPS KVM hypercall shim. It recognizes guest `HYPCALL` instructions, extracts the register-based hypercall ABI, and currently reports all hypercalls as unimplemented.

## Important APIs/Data Structures
- `kvm_mips_emul_hypcall()` decodes a `HYPCALL` instruction and decides whether the exit should be treated as a hypercall or as an emulation failure.
- `kvm_mips_handle_hypcall()` reads the guest ABI inputs from `v0` and `a0`-`a3` and routes them to `kvm_mips_hypercall()`.
- `kvm_mips_hypercall()` is the implementation hook; in this file it only returns `-KVM_ENOSYS` through `v0`.
- `MAX_HYPCALL_ARGS` documents that only four argument registers are read.

## Control Flow
- The instruction decoder extracts the 10-bit hypercall code from `inst.co_format.code`.
- Only code `0` is considered a valid hypercall entry point and returns `EMULATE_HYPERCALL`; all other encodings are rejected with `EMULATE_FAIL`.
- On handling, the code copies guest registers `gprs[2]`, `gprs[4]`, `gprs[5]`, `gprs[6]`, and `gprs[7]` into a local ABI view and passes them to `kvm_mips_hypercall()`.
- The return path writes the result back to guest `v0` and tells the main exit loop to resume the guest.

## Dependencies
- Depends on generic KVM types from `linux/kvm_host.h` and the paravirtual error code definitions in `linux/kvm_para.h`.
- Intended to be reached from the exit-dispatch logic in the wider KVM/MIPS subsystem.

## Integration Points
- Serves as the architecture-specific implementation point for any future KVM paravirtual hypercall ABI on MIPS guests.
- Integrates with the general emulation result enum used by the exit handlers.

## Risks
- Hypercall support is intentionally skeletal; guests expecting real paravirtual services will only see `-KVM_ENOSYS`.
- The decoder only accepts hypercall code `0`, so any broader encoding contract would need explicit extension here.
- Because the function resumes the guest after reporting `-KVM_ENOSYS`, unsupported guests may spin on repeated failed hypercalls.

## Test/Build Signals
- Debug logging prints the guest PC and decoded hypercall code, which is the clearest runtime signal that this path was reached.
- Functional validation is simple: an invoked hypercall should leave `v0 = -KVM_ENOSYS` and continue guest execution.

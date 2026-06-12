# Research: sources/linux/arch/riscv/kvm/vcpu_sbi.c

## Purpose
Central SBI dispatcher/state manager for RISC-V KVM vCPUs. It registers known SBI extensions, gates them through per-vCPU enable/disable state, exposes ONE_REG interfaces for extension and extension-state control, and executes SBI ecalls.

## Important APIs/data structures
- `struct kvm_riscv_sbi_extension_entry sbi_ext[]`: static registry binding logical extension IDs to handler descriptors.
- `struct kvm_vcpu_sbi_context`: stores `ext_status[]`, return bookkeeping, and per-extension state enablement.
- `kvm_riscv_vcpu_sbi_ecall()`: main ecall dispatch path.
- `kvm_riscv_vcpu_set/get_reg_sbi_ext()` and `..._set/get_reg_sbi()`: KVM ONE_REG accessors for extension toggles and state payloads.
- Lifecycle hooks `kvm_riscv_vcpu_sbi_init()`, `..._deinit()`, and `..._reset()`.

## Control flow
- Extension lookup first resolves a logical index, then tests per-vCPU availability/enablement.
- Userspace can enumerate and mutate extension bits before first run through the single-bit and bitmap-style register interfaces.
- State-bearing extensions are enumerated separately and delegated to extension-specific get/set callbacks.
- During guest ecall handling, the dispatcher resolves `a7`, invokes the extension handler, then interprets returned trap/user-exit/error metadata to either redirect a trap, exit to userspace, or complete the ecall in-kernel.
- Init probes each extension, applies `default_disabled`, and runs extension-specific init hooks; reset/deinit iterate the same table.

## Dependencies
- Depends on all extension descriptors declared in sibling files such as `vcpu_sbi_base.c`, `vcpu_sbi_replace.c`, `vcpu_sbi_fwft.c`, and `vcpu_sbi_sta.c`.
- Uses generic KVM ONE_REG interfaces and RISC-V guest register context (`a0`-`a7`, `sepc`).

## Integration points
- This is the fan-in point for all SBI ecall handling from the vCPU run loop.
- Userspace VM management can enable/disable SBI extensions and state via KVM register ioctls before execution.
- Extension descriptors plug in probe/init/reset/state hooks here.

## Risks
- Incorrect `ext_status` initialization changes guest ABI surface.
- The ecall path mixes SBI v0.1 and modern SBI return conventions; mistakes here would corrupt guest registers.
- State register enumeration must remain aligned with each extension’s internal layout or migration/save-restore breaks.

## Test/build signals
- Build signal is presence of extension descriptors and optional `CONFIG_RISCV_SBI_V01` / `CONFIG_RISCV_PMU_SBI` stubs.
- Runtime validation comes from successful SBI probing, correct userspace exits for forwarded ecalls, and stable KVM ONE_REG enumeration for SBI extension/state controls.

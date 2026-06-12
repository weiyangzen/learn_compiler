# Research: sources/linux/arch/arm64/kvm/hyp/nvhe/hyp-init.S

## Purpose
This file performs early EL2 initialization in idmapped code. It handles the initial host SMCCC entry, per-CPU bring-up via PSCI, stub HVC reset services, and the one-shot page-table switch into the fully initialized pKVM stage-1 mapping.

## Important APIs/data structures
- `__kvm_hyp_init` is the initial idmap vector entry that accepts the host SMCCC init call.
- `___kvm_hyp_init` programs MAIR, HCR, TPIDR_EL2, VTTBR/VTCR/TTBR0/TCR, enables the EL2 MMU, invalidates stale TLB state, and installs the host vector.
- `kvm_hyp_cpu_entry` and `kvm_hyp_cpu_resume` are PSCI boot/resume entry points used by `psci-relay.c`.
- `__kvm_handle_stub_hvc` handles EL2 stub reset and soft-restart HVCs.
- `__pkvm_init_switch_pgd` disables the MMU, installs a new TTBR0_EL2, changes stack pointer, reenables the MMU, and tail-calls a supplied function.

## Control flow
- Host init enters through `__kvm_hyp_init`, rejects unrelated SMCCC IDs, and calls `___kvm_hyp_init` with a physical pointer to `kvm_nvhe_init_params`.
- `___kvm_hyp_init` consumes those parameters to establish the first working EL2 execution environment and then returns to EL1 with `SMCCC_RET_SUCCESS`.
- Secondary CPU paths validate they really booted in EL2, initialize EL2 state, run `___kvm_hyp_init`, and then branch to the PSCI relay return stub provided in `x29`.
- Later pKVM setup in `setup.c` re-enters via `__pkvm_init_switch_pgd` to swap from temporary mappings to the rebuilt hyp page tables without leaving idmapped execution.

## Dependencies
- Uses low-level EL2 setup macros from `asm/el2_setup.h`, address translation helpers from `asm/kvm_mmu.h`, and alternative patching for CnP/BTI/ptrauth features.
- Consumes `struct kvm_nvhe_init_params` fields populated in C by `hyp-main.c` and `setup.c`.
- The PSCI entry symbols are called by firmware through the relay code in `psci-relay.c`.

## Integration points
- The host trap vector installed here is defined in `host.S`.
- `setup.c::__pkvm_init()` depends on `__pkvm_init_switch_pgd` being callable indirectly through a physical pointer without kCFI complaints.
- Stub HVC reset handling is reachable from `host.S::__host_hvc` on non-protected systems.

## Risks
- Any mistake in register programming or TLB/MMU sequencing bricks EL2 initialization very early, before rich diagnostics are available.
- Secondary CPU paths intentionally park forever if a core comes up in EL1 or if unexpected C return paths occur.
- The file must preserve SMCCC callee-saved expectations while still setting up enough state to run C code.

## Test/build signals
- `SYM_TYPED_FUNC_START(__pkvm_init_switch_pgd)` documents an explicit kCFI integration constraint.
- Alternative blocks for CnP, BTI, and ptrauth show this code is expected to survive multiple CPU feature combinations.
- The entire file lives in `.idmap.text`, which is a strong build-time signal that address assumptions differ from normal hyp text.

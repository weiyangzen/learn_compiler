# Research: sources/linux/arch/arm64/kvm/hyp/nvhe/hyp-main.c

## Purpose
This is the central nVHE host-side trap dispatcher and hypercall bridge. It translates trapped HVC, SMC, abort, and selected SYS64 events into C handlers, brokers pKVM initialization and VM operations, and coordinates host vs protected-guest vCPU execution.

## Important APIs/data structures
- `DEFINE_PER_CPU(struct kvm_nvhe_init_params, kvm_init_params)` stores per-CPU initialization state consumed by assembly entry code.
- The `host_hcall[]` table maps KVM host SMCCC IDs to handler functions, covering initialization, TLB, tracing, VGIC, and pKVM lifecycle operations.
- `handle_trap()` is the top-level EL2 trap dispatcher called from `host.S`.
- `handle_host_hcall()` implements HVC hypercall decoding and protected-mode gating.
- `handle_host_smc()` routes SMCs through PSCI, FF-A, or raw forwarding.
- `handle___kvm_vcpu_run()` bridges host vCPUs into `switch.c::__kvm_vcpu_run()`, with special state flush/sync for protected vCPUs.

## Control flow
- A host trap enters from assembly with a saved `kvm_cpu_context`; `handle_trap()` inspects `ESR_EL2` and dispatches by exception class.
- HVC traps go through `handle_host_hcall()`, which validates the SMCCC range, restricts early privileged calls after pKVM initialization, and invokes the appropriate handler from `host_hcall[]`.
- SMC traps go through `handle_host_smc()`, which first filters unsupported immediates/64-bit function IDs, then tries PSCI handling, then FF-A handling, then raw forwarding.
- Protected vCPU runs use `flush_hyp_vcpu()` before entering the generic guest switch path and `sync_hyp_vcpu()` after exit so host-owned state is mirrored back.
- Abort traps are delegated to `mem_protect.c::handle_host_mem_abort()`, while MTE-specific SYS64 traps may be reinjected as host undef exceptions.

## Dependencies
- Pulls together FF-A proxying, PSCI relay, memory protection, tracing, TLB maintenance, VGIC save/restore, timer save/restore, and pKVM VM metadata helpers.
- Depends on assembly stubs in `host.S` for entry/return and in `hyp-init.S` for first-time initialization.
- Uses tracepoints from `asm/kvm_hypevents.h` to annotate transitions like HVC/SMC/guest entry/host return.

## Integration points
- This file is the hub between trapped host execution and most of the other `nvhe` translation units in the work item.
- It exposes host-visible services by encoding them in the `host_hcall[]` table, so any new pKVM service typically needs a handler added here.
- The return-value ABI is the shared `struct kvm_cpu_context` register layout used by assembly entry/exit code and SMCCC forwarding.

## Risks
- The file mixes early-boot privileged hypercalls with post-initialization runtime hypercalls; the `hcall_min/hcall_max` gating is therefore critical.
- Protected-vCPU state synchronization spans FPSIMD/SVE, debug state, VGIC, fault info, and guest-visible HCR bits; omissions can leak or corrupt host/guest state.
- Unexpected trap classes default to `BUG()`, so unsupported host behavior can crash EL2 rather than being recoverable.

## Test/build signals
- `BUILD_BUG_ON(ARRAY_SIZE(host_hcall) != __KVM_HOST_SMCCC_FUNC_MAX)` checks the HVC dispatch table contract at build time.
- Many handlers return explicit negative errno values through host registers, which is a runtime correctness signal used by the host-side KVM code.
- Static key checks around `kvm_protected_mode_initialized` and early-finalize comments show this file is sensitive to boot ordering and per-CPU finalization semantics.

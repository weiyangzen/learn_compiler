# Research: sources/linux/arch/powerpc/kvm/book3s_hv_nestedv2.c

## Purpose
This file implements the newer nested-v2 interface for Book3S HV guests. Instead of manually marshalling nested state via an L1-owned `hv_guest_state` structure and shadow partition table semantics, it exchanges guest state with the L0 hypervisor using guest-state buffers (GSB/GSM), manages nested-v2 run input/output buffers, and exposes helpers for caching, flushing, and reloading specific guest-state IDs.

## Important APIs/Data Structures
- `__kvmhv_is_nestedv2`: static key exported to the rest of KVM to indicate the nested-v2 path is enabled.
- `struct kvmhv_nestedv2_io`: per-vCPU nested-v2 I/O state carrying config, input/output buffers, guest-state messages, and a validity bitmap.
- `gs_msg_ops_kvmhv_nestedv2_config_*()`: describe and parse nested-v2 configuration elements such as minimum run-output size plus input/output buffer descriptors.
- `gs_msg_ops_vcpu_fill_info()` / `gs_msg_ops_vcpu_refresh_info()`: the core marshalling layer. They map dozens of `KVMPPC_GSID_*` IDs onto `struct kvm_vcpu` and `struct kvmppc_vcore` fields.
- `kvmhv_nestedv2_vcpu_create()`: issues the L0 `plpar_guest_create_vcpu()` call and then allocates/configures the host-side run buffers.
- `kvmhv_nestedv2_flush_vcpu()`: serializes dirty thread-wide and guest-wide state back into the run-input buffer before an L0 run.
- `kvmhv_nestedv2_parse_output()`: imports run-output fields after an L0 nested-v2 exit.
- `__kvmhv_nestedv2_mark_dirty()` / `__kvmhv_nestedv2_cached_reload()`: selective state synchronization helpers used by the rest of the KVM HV code.
- `kvmhv_nestedv2_set_ptbl_entry()` and `kvmhv_nestedv2_set_vpa()`: dedicated control-plane helpers for partition/process table setup and VPA registration.

## Control Flow
- Initialization begins in `kvmhv_nestedv2_vcpu_create()`: create the L0 nested vCPU with `plpar_guest_create_vcpu()`, then call `kvmhv_nestedv2_host_create()` to build the host-side GSM/GSB plumbing.
- `kvmhv_nestedv2_host_create()` first allocates a config message, queries the minimum run-output size, allocates the run-output buffer, then creates a full-state vCPU message and corresponding run-input buffer.
- It also creates a guest-wide message (`KVMPPC_GS_FLAGS_WIDE`) for vcore-scoped state and pre-fills the validity bitmap so cached reload logic knows what is already authoritative.
- `gs_msg_ops_vcpu_fill_info()` serializes selected GSIDs into a buffer. It covers GPRs, CR/XER/CTR/LR/NIA, SRR/SPRGs, fault state, PMU state, timing/decrementer values, vector/FP state, and selected vcore attributes such as LPCR/VTB/TB offset.
- `gs_msg_ops_vcpu_refresh_info()` performs the inverse parse and sets `io->valids` bits for any state IDs actually returned.
- `kvmhv_nestedv2_flush_vcpu()` first sends guest-wide data, then repacks thread-wide data into the run-input buffer, and always appends the HDEC expiry time limit expected by the nested run call path.
- `__kvmhv_nestedv2_cached_reload()` only fetches a GSID from L0 when its validity bit is clear, making the interface behave like a demand-filled cache rather than a mandatory full-state round-trip.
- `__kvmhv_nestedv2_reload_ptregs()` and `__kvmhv_nestedv2_mark_dirty_ptregs()` specialize that mechanism for architected register state.

## Dependencies
- The PowerPC guest-state buffer framework from `asm/guest-state-buffer.h`: `kvmppc_gsb_*`, `kvmppc_gsm_*`, `kvmppc_gse_*`, and `kvmppc_gsbm_*`.
- pseries nested hypervisor calls: `plpar_guest_create_vcpu()` and the send/receive semantics behind guest-state buffers.
- `struct kvm_vcpu` and `struct kvmppc_vcore` field layout; the file hard-codes many `KVMPPC_GSID_*` to in-memory field mappings.
- Trace and logging infrastructure for failure reporting.

## Integration Points
- Used when `book3s_hv_nested.c` selects nested-v2 instead of the older nested-v1 implementation.
- Other KVM HV code paths call `mark_dirty`, `cached_reload`, and `parse_output` helpers to synchronize precise pieces of state around nested-v2 entry/exit.
- `kvmhv_nestedv2_set_ptbl_entry()` is the nested-v2 backend used by the generic partition-table programming path.
- The run-input/run-output buffers integrate with the eventual nested run hypercall path outside this file; this file is the state transport layer rather than the runner.

## Risks
- The file relies on a large, manually maintained GSID-to-field mapping. Any ABI drift between guest-state IDs and in-kernel structures will silently desynchronize nested state.
- Validity/dirty tracking is subtle. Incorrect `valids` handling could cause stale cached state to be reused or necessary updates not to be sent to L0.
- Guest-wide and thread-wide fields share the same fill/refresh machinery but have different flag semantics; mixing them incorrectly would corrupt state exchange.
- Error handling is largely immediate-return. Partial initialization failures must free all allocated buffers/messages in the correct order.
- Some fields are intentionally excluded or specially treated, such as `LOGICAL_PVR`; those policy exceptions are easy to regress.

## Test/Build Signals
- Compile-time signal: requires the guest-state buffer infrastructure and Book3S HV nesting support.
- Runtime signal: `kvmhv_nested_init()` in the companion nested file must have enabled the nested-v2 static key after firmware capability negotiation.
- Functional signal: nested-v2 vCPU creation, partition-table updates, VPA registration, and repeated run-input/run-output exchanges should complete without `KVM-NESTEDv2` error logs.
- Regression signal: any change to `KVMPPC_GSID_*` definitions, `struct kvm_vcpu` layout, or nested run buffer formats should be paired with nested-v2 state round-trip coverage.

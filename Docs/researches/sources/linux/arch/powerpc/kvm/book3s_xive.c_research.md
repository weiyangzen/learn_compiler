# Research: sources/linux/arch/powerpc/kvm/book3s_xive.c

## Purpose
This file implements the common in-kernel XIVE interrupt virtualization backend used for XICS-over-XIVE mode on Book3S PowerPC guests. It handles guest XICS hcalls on top of XIVE hardware, interrupt source targeting and masking, vCPU presenter lifecycle, migration save/restore translation, passthrough interrupt switching, queue provisioning, and debug instrumentation.

## Important APIs/data structures
- Hcall handlers: `xive_vm_h_xirr()`, `xive_vm_h_ipoll()`, `xive_vm_h_cppr()`, `xive_vm_h_eoi()`, and `xive_vm_h_ipi()`.
- Queue/interrupt helpers: `xive_vm_ack_pending()`, `xive_vm_scan_interrupts()`, `xive_vm_push_pending_to_hw()`, `xive_vm_source_eoi()`, and `xive_irq_trigger()`.
- Routing and masking helpers: `xive_lock_and_mask()`, `xive_lock_for_unmask()`, `xive_finish_unmask()`, `xive_target_interrupt()`, and `kvmppc_xive_select_target()`.
- Public control APIs: `kvmppc_xive_set_xive()`, `kvmppc_xive_get_xive()`, `kvmppc_xive_int_on()`, `kvmppc_xive_int_off()`, `kvmppc_xive_set_icp()`, `kvmppc_xive_set_mapped()`, `kvmppc_xive_clr_mapped()`, `kvmppc_xive_connect_vcpu()`, and `kvmppc_xive_xics_hcall()`.
- Migration helpers: `xive_pre_save_scan()`, `xive_post_save_scan()`, `xive_get_source()`, `xive_set_source()`, and delayed-IRQ restore support.
- Device lifecycle hooks: `kvmppc_xive_create()`, `kvmppc_xive_release()`, and KVM device attr dispatchers.
- Data structures from `book3s_xive.h` dominate the implementation: `kvmppc_xive`, `kvmppc_xive_vcpu`, `kvmppc_xive_src_block`, and `kvmppc_xive_irq_state`.

## Control flow
- Guest XICS hcalls enter `kvmppc_xive_xics_hcall()`, which dispatches to the corresponding XIVE-backed handler.
- `H_XIRR`/`H_IPOLL` collect hardware pending state and scan software queues to identify the highest-priority deliverable interrupt, potentially synthesizing IPIs from `mfrr`.
- `H_CPPR` updates the guest masking threshold and either pushes newly visible pending work to hardware or scavenges rerouted interrupts from queues that became masked.
- `H_EOI` synchronizes against concurrent retargeting/masking, performs source EOI behavior (including LSI retrigger), reevaluates queue state, and updates hardware CPPR.
- Source routing flows through `kvmppc_xive_set_xive()`: ensure queue provisioning, lock and mask/unmask as needed, select a target queue/vCPU, configure hardware routing, and update saved guest priority.
- Passthrough switching (`set_mapped`/`clr_mapped`) swaps a guest source between its emulated IPI backing interrupt and a host IRQ while preserving pending PQ semantics as much as possible.
- vCPU connect allocates a VP, backing IPI, queues, and escalations, then programs the presenter for guest use. Cleanup reverses all of that and disables any still-routed sources.
- Migration save converts XIVE state into an XICS-compatible view by globally masking/syncing all sources, scanning queues to reconstruct pending state, and restoring masks after the scan.
- Device creation/release and attr get/set expose the functionality as a KVM device and debugfs node.

## Dependencies
- Depends on XIVE hardware helpers (`xive_native_*`, TIMA MMIO access, ESB operations), OPAL/platform support, and KVM Book3S/XICS definitions.
- Uses generic KVM vCPU iteration, vcpu mutex exclusion, device-attribute plumbing, and debugfs/seq_file infrastructure.
- Cooperates with assembly guest entry/exit through `vcpu->arch.xive_cam_word`, `xive_saved_state`, and escalation fields used in fast paths outside this file.

## Integration points
- Shares common structures and helper declarations with `book3s_xive.h`.
- Native XIVE mode in `book3s_xive_native.c` reuses many common helpers from this file, including queue/source cleanup and target selection.
- Book3S guest execution paths invoke `kvmppc_xive_push_vcpu()` and `kvmppc_xive_pull_vcpu()` around guest entry/exit.
- Userspace interacts through KVM device attrs that mimic XICS interfaces while being backed by XIVE hardware semantics.

## Risks
- The file is concurrency-heavy: source-block spinlocks, VM mutexes, vcpu mutexes, atomics, and explicit memory barriers all encode assumptions about races between hcalls, queue updates, EOI, retargeting, passthrough changes, and guest entry.
- The masking/unmasking model preserves queue accounting by keeping masked interrupts targeted; this is subtle and vulnerable to regressions if source state transitions are simplified incorrectly.
- Migration handling intentionally reconstructs XICS-like state from a different hardware model; edge cases around queued plus masked interrupts are documented as lossy/coalescing-tolerant and need careful review.
- Passthrough switching depends on PQ bit interpretation and `irq_set_vcpu_affinity()` semantics; mismatches can lose interrupts or leave stale queue occupancy.

## Test/build signals
- Build signals include successful linkage against XIVE native helpers, KVM device ops, and debugfs support.
- Runtime signals include correct XICS hcall behavior, stable interrupt delivery under retargeting and masking, proper vCPU connection/cleanup, and successful passthrough mapping transitions.
- Migration-oriented `get_source`/`set_source` paths and debugfs queue/source dumps are especially useful signals because they exercise the most stateful and least local logic in the file.

# Research: sources/linux/arch/x86/kvm/xen.c

## Purpose
Implements KVM’s Xen paravirtual emulation on x86: shared-info setup, runstate publishing, Xen timer delivery, hypercall interception, event-channel routing, and eventfd-backed outbound delivery.

## Important APIs/Data Structures
- `DEFINE_STATIC_KEY_DEFERRED_FALSE(kvm_xen_enabled, HZ)` gates Xen-specific fast paths.
- Uses `gfn_to_pfn_cache` instances for Xen shared info, runstate, vCPU info, and pvclock mappings.
- Core entry points include `kvm_xen_hvm_set_attr()/get_attr()`, `kvm_xen_vcpu_set_attr()/get_attr()`, `kvm_xen_hypercall()`, `kvm_xen_set_evtchn_fast()`, `kvm_xen_hvm_evtchn_send()`, `kvm_xen_init_vm()/destroy_vm()`, and `kvm_xen_init_vcpu()/destroy_vcpu()`.
- `struct evtchnfd` models outbound event-channel senders that target either another Xen port or an `eventfd`.

## Control Flow
- Setup paths initialize GPC caches, vm/vcpu Xen state, and optionally map guest-shared pages; teardown paths stop timers, deactivate caches, and drop `eventfd` references.
- Timer flow: guest configures timer attributes, `kvm_xen_start_timer()` translates guest absolute time into host monotonic time, `xen_timer_callback()` injects directly when possible or marks pending and kicks the vCPU.
- Runstate flow: `kvm_xen_update_runstate()` accumulates time buckets and `kvm_xen_update_runstate_guest()` writes compat/native runstate structures, including split-page and update-bit handling.
- Event-channel flow: fast path updates shared-info and per-vCPU pending state; slow path borrows the VM mm and refreshes GPC mappings when guest pages are unavailable.
- Hypercall flow decodes calling convention by guest mode, handles selected Xen ops in-kernel, and falls back to `KVM_EXIT_XEN` userspace completion when unsupported or userspace-mediated.

## Dependencies
- Depends on `x86.h`, `xen.h`, `hyperv.h`, `irq.h`, Xen public interface headers, KVM tracing, eventfd, pvclock helpers, APIC delivery, GPC refresh helpers, SRCU, timers, and guest memory access helpers.

## Integration Points
- Serves as the implementation behind inline hooks in `xen.h`.
- Cooperates with generic x86 KVM register access, LAPIC injection, userspace `KVM_RUN` exits, IRQ routing, and Hyper-V hypercall multiplexing.
- Userspace configures Xen behavior through HVM/vCPU attribute ioctls and receives unresolved hypercalls via `KVM_EXIT_XEN`.

## Risks
- Guest-memory cache refresh and split-page runstate writes are concurrency-sensitive; races can lose notifications or corrupt guest-visible Xen state.
- Timer translation mixes guest pvclock, host TSC, and migration fallback paths, so stale clock data can skew expiration behavior.
- Event-channel delivery spans shared-info, vcpu-info, LAPIC vectors, and optional `eventfd` forwarding; failures can appear as dropped or stuck interrupts.
- Many ABI layout checks rely on `BUILD_BUG_ON()` against Xen compat structs; layout drift breaks the build or guest ABI.

## Test/Build Signals
- Built as part of x86 KVM when Xen support is enabled.
- Compile-time layout assertions validate native/compat Xen struct offsets and sizes.
- Tracepoint `trace_kvm_xen_hypercall()` and warning paths provide runtime observability for hypercalls and invalid states.

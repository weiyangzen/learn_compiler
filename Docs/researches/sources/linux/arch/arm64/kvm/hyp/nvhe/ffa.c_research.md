# Research: sources/linux/arch/arm64/kvm/hyp/nvhe/ffa.c

## Purpose
This file implements the nVHE FF-A proxy for host-originated SMC calls. It lets the host use a limited FF-A interface while preventing it from exposing guest-owned pages to the secure world without the hypervisor first validating and updating host stage-2 ownership state.

## Important APIs/data structures
- `struct kvm_ffa_descriptor_buffer` stores a large scratch buffer used to reassemble fragmented retrieve responses during reclaim.
- `struct kvm_ffa_buffers` tracks RX/TX mailboxes for hyp and host sides, guarded by `hyp_spinlock_t`.
- `kvm_host_ffa_handler()` is the host trap entry point used by `hyp-main.c`.
- `hyp_ffa_init()` allocates mailbox roles, negotiates firmware FF-A version support, and initializes proxy state.
- `do_ffa_rxtx_map()`, `do_ffa_mem_xfer()`, `do_ffa_mem_frag_tx()`, and `do_ffa_mem_reclaim()` are the key policy handlers around share/lend/reclaim flows.

## Control flow
- `hyp_ffa_init()` probes FF-A via SMCCC, chooses a compatible version, and splits the provided proxy pages into hyp TX, hyp RX, and descriptor scratch storage.
- `kvm_host_ffa_handler()` first recognizes FF-A function IDs, enforces that `FFA_VERSION` is negotiated before most other commands, then dispatches to handlers or falls back to passthrough for explicitly allowed calls.
- RX/TX mapping first maps hyp mailboxes into firmware, then marks the host buffers shared with hyp and pins them before exposing them as active proxy buffers.
- Share/lend flows copy the host descriptor into hyp memory, validate layout and sender metadata, mark constituent ranges shared in host stage-2 via `__pkvm_host_share_ffa()`, then reissue the FF-A call to EL3.
- Reclaim reconstructs the full memory descriptor by issuing retrieve and fragment receive calls, then reclaims the FF-A handle and transitions the ranges back to host-owned state.

## Dependencies
- SMCCC helpers from `nvhe/arm-smccc.h` are used for all firmware calls.
- Memory-state transitions depend on `mem_protect.c` helpers such as `__pkvm_host_share_hyp()`, `__pkvm_host_unshare_hyp()`, `__pkvm_host_share_ffa()`, `__pkvm_host_unshare_ffa()`, and `hyp_pin_shared_mem()`.
- Host register access and return-value marshalling depend on `nvhe/trap_handler.h` and `struct kvm_cpu_context`.
- FF-A structure parsing depends on Linux FF-A UAPI definitions and version-sensitive helpers such as `ffa_mem_desc_offset()`.

## Integration points
- `hyp-main.c` calls `kvm_host_ffa_handler()` from trapped host SMC handling.
- `setup.c` invokes `hyp_ffa_init()` during final pKVM initialization once allocator and ownership machinery are ready.
- The logic shares ownership state with the host stage-2 memory model, so FF-A transactions participate in the same host/hyp/guest page-state bookkeeping as ordinary pKVM donation/sharing.

## Risks
- The file explicitly documents partial-rollback failure modes: once a fragmented transaction advances far enough, some page ranges may remain permanently shared even if later cleanup fails.
- The design assumes EL3/SPMD is trusted enough to avoid arbitrary non-secure memory exposure on forwarded non-proxied calls.
- Version negotiation is global and serialized; mismatched downgrade attempts or firmware quirks can disable the proxy entirely.
- RX/TX handling is intentionally serialized on host buffer locks because rollback requires global mailbox state to remain stable.

## Test/build signals
- Multiple `WARN_ON()` paths check rollback failures, bogus retrieve metadata, and unexpected firmware responses.
- `BUILD_BUG_ON()` in `do_ffa_mem_xfer()` constrains macro use to share/lend handlers only.
- Runtime gating on `kvm_host_psci_config.smccc_version` and `FFA_VERSION` probing means the proxy compiles in broadly but stays inert on unsupported firmware.

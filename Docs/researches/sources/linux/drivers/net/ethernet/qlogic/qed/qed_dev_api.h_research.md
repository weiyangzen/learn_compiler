# Research: sources/linux/drivers/net/ethernet/qlogic/qed/qed_dev_api.h

## Purpose
`qed_dev_api.h` declares the shared device-management interface implemented mainly by `qed_dev.c`. It defines the parameter structures and enums used for driver load and hardware initialization, exposes resource and hardware lifecycle calls, and provides helper APIs for PTT access, DMAE copies, chain allocation, resource-ID translation, LLH filters, coalescing, PF bandwidth, final cleanup, and doorbell recovery.

## Important APIs/Data Structures
- Load policy: `enum qed_override_force_load` and `struct qed_drv_load_params` describe crash-kernel role, MFW load-lock timeout, engine-reset avoidance, and force-load override behavior.
- Hardware initialization: `struct qed_hw_init_params` carries tunnel configuration, hardware-start flag, interrupt mode, NPAR tx-switch policy, firmware binary pointer, and load parameters into `qed_hw_init`.
- Core lifecycle prototypes include `qed_init_dp`, `qed_init_struct`, `qed_resc_alloc`, `qed_resc_setup`, `qed_resc_free`, `qed_hw_prepare`, `qed_hw_init`, `qed_hw_stop`, `qed_hw_stop_fastpath`, `qed_hw_start_fastpath`, `qed_hw_timers_stop_all`, and `qed_hw_remove`.
- Register-access mediation uses `qed_ptt_acquire`, `qed_ptt_acquire_context`, and `qed_ptt_release`.
- DMAE and chain utilities include `qed_dmae_host2grc`, `qed_dmae_grc2host`, `qed_dmae_host2host`, `qed_chain_alloc`, and `qed_chain_free`.
- LLH support declares `enum qed_eng`, `enum qed_llh_prot_filter_type_t`, MAC/protocol add/remove helpers, and engine-affinity helpers.
- Doorbell recovery is exposed through `qed_db_recovery_add` and `qed_db_recovery_del` using `enum qed_db_rec_width` and `enum qed_db_rec_space` from included headers.

## Control Flow
- A typical probe path initializes debug and structure defaults, prepares hardware with `qed_hw_prepare`, allocates and sets up resources, and then calls `qed_hw_init` with a populated `qed_hw_init_params`.
- Runtime callers acquire a PTT at exported operation boundaries, perform register or DMAE work, and release the PTT at the end of the flow.
- Queue users call firmware-ID translation helpers to convert PF-relative queue, vport, and RSS IDs into engine-relative values before programming firmware contexts.
- Filter users add LLH MAC or protocol filters when starting protocol steering and remove them as queues, netdev addresses, or storage listeners are torn down.
- Shutdown paths can stop only fastpath traffic or stop all hardware, then free resources and remove hardware state.

## Dependencies
- Includes Linux type, kernel, slab, QED chain, QED public interface, and interrupt definitions.
- The declarations depend on opaque core structs such as `struct qed_dev`, `struct qed_hwfn`, `struct qed_ptt`, `struct qed_chain`, `struct qed_queue_cid`, `struct qed_dmae_params`, and `struct qed_tunnel_info` defined in neighboring driver headers.
- Constants and enums used by the prototypes come from QED public and internal headers, including interrupt modes, doorbell recovery attributes, and resource IDs.

## Integration Points
- This header is the internal contract between the common QED device layer and protocol/client-specific code in the same driver family.
- `qed_fcoe.c` uses APIs declared here for PTT acquisition, queue-manager PQ lookup, context setup, and statistics register reads.
- Higher-level Ethernet, RDMA, storage, SR-IOV, and management paths use these declarations to avoid reaching directly into `qed_dev.c` internals.
- Hardware recovery and debug paths use the final-cleanup and doorbell-recovery APIs to repair firmware state without duplicating low-level register flows.

## Risks
- This header exposes low-level hardware controls; incorrect call ordering can access registers before PTT/MCP/init state exists or after teardown.
- Many functions return negative errno values but some teardown helpers are void, so callers need to understand which failures can be reported.
- `qed_ptt_acquire_context` is explicitly context-sensitive; using sleep-capable acquisition in atomic context can break kernel execution rules.
- LLH and coalescing helpers assume resources were discovered and initialized; calling them before `qed_resc_setup` or after `qed_resc_free` risks null or stale driver state.
- Because this is a broad internal API, signature changes can ripple through multiple protocol modules.

## Test/Build Signals
- A full driver build should catch prototype drift between this header and `qed_dev.c`.
- Config builds with FCoE, RDMA, LL2, SR-IOV, PF, and VF support help ensure all consumers see the same declarations.
- Static analysis should verify PTT acquire/release pairing and atomic-context use of `qed_ptt_acquire_context`.
- Runtime smoke tests should probe, configure queues and filters, update coalescing and bandwidth, then unload cleanly with no leaks or lockdep warnings.

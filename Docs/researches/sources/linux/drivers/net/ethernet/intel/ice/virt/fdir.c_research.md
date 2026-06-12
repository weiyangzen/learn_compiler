# Research: sources/linux/drivers/net/ethernet/intel/ice/virt/fdir.c

## Purpose
`virt/fdir.c` implements VF-requested Flow Director (FDIR) filters over virtchnl. It validates VF filter add/delete requests, parses structured and raw protocol patterns, configures flow profiles, programs filters through a VF control VSI, tracks rule IDs and counters, handles asynchronous programming completion, and cleans up all VF FDIR resources.

## Important APIs/Data Structures
Public APIs are `ice_vc_add_fdir_fltr`, `ice_vc_del_fdir_fltr`, `ice_vf_fdir_init`, `ice_vf_fdir_exit`, `ice_vc_fdir_irq_handler`, and `ice_flush_fdir_ctx`. Key internal structures are `struct virtchnl_fdir_fltr_conf`, `enum ice_fdir_tunnel_type`, `struct virtchnl_fdir_inset_map`, and the `struct ice_vf_fdir` fields declared in `fdir.h`. Rule storage uses an `idr` plus `fdir_rule_list`; profile storage uses per-flow/tunnel `struct ice_fd_hw_prof` arrays and parser profile caches for raw filters.

## Control Flow
Add flow starts with FDIR feature, VF state, capability, VSI ID, and capacity checks. The first real rule creates/opens a VF control VSI. The request is parsed as either raw parser-based flow or structured virtchnl headers. Structured flows parse protocol headers and actions, configure an input set/profile, reject profile conflicts and duplicate rules, allocate a rule ID, set a pending IRQ context/timer, and program the hardware filter. Raw flows create parser profiles from packet/mask data, install parser flow profiles when needed, then use the same asynchronous programming path. Delete flow looks up `flow_id`, sets pending context, writes a delete descriptor, and removes now-unused profiles. Completion arrives through the control VSI Rx descriptor IRQ or a 10 ms timeout; `ice_flush_fdir_ctx` runs later from service task context to verify descriptor status, update counters/list ownership, send virtchnl responses, and clear context flags.

## Dependencies
The file includes `ice.h`, `ice_base.h`, `ice_lib.h`, `ice_flow.h`, and `ice_vf_lib_private.h`. It depends on virtchnl FDIR structures, ice parser library, flow profile APIs, FDIR descriptor generation/programming, VF control VSI helpers, service task scheduling, timers, spinlocks, IDR, and hardware FD table counters.

## Integration Points
Virtchnl dispatch calls add/delete through ops tables. `ice_vf_lib.c` initializes/exits VF FDIR state on VF creation and reset and releases the control VSI. The ice service task calls `ice_flush_fdir_ctx` when `ICE_FD_VF_FLUSH_CTX` is set. The Rx path for the control VSI calls `ice_vc_fdir_irq_handler` with programming completion descriptors.

## Risks
Only one VF FDIR request can be in flight per VF; concurrent requests return busy-like failures. Async programming has multiple rollback paths where IDR entries, timers, profiles, parser buffers, and counters must stay consistent. Raw parser profiles and structured profiles have separate lifetime rules. Profile conflicts between "other" and specific L4 flows are subtle. The code caps each VF at 128 filters and also depends on hardware FD table availability.

## Test/Build Signals
Build requires `CONFIG_PCI_IOV` and FDIR support. Runtime tests should cover add/delete success, validate-only requests, duplicate rules, profile conflicts, raw packet rules, unsupported headers/actions, queue/drop/mark actions, FD table full, control VSI setup failure, timeout path, descriptor failure status, VF reset cleanup, and service-task flushing after IRQ completion.

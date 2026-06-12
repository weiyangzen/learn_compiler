# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_pfvf_pf_msg.c

## Purpose
Implements PF-side higher-level messaging helpers for notifying VFs about lifecycle events and serving block-message payload providers.

## Important APIs/Data Structures
Public entry points are `adf_pf2vf_notify_restarting`, `adf_pf2vf_wait_for_restarting_complete`, `adf_pf2vf_notify_restarted`, `adf_pf2vf_notify_fatal_error`, `adf_pf_capabilities_msg_provider`, and `adf_pf_ring_to_svc_msg_provider`.

## Control Flow
Lifecycle notifiers walk all enabled VFs, track restart state, and send PF2VF messages where the VF is initialized and compatibility permits it. The wait helper polls restart completion flags with bounded retries. Block-message providers serialize capability and ring-to-service data into protocol payloads for the lower PF protocol layer.

## Dependencies
Depends on PCI SR-IOV VF enumeration, PFVF protocol constants, and the lower-level `adf_send_pf2vf_msg` transport.

## Integration Points
Used by SR-IOV disable/restart flows and by the PF protocol implementation when satisfying VF block-message requests.

## Risks
The code assumes VF bookkeeping (`init`, `restarting`, `vf_compat_ver`) stays coherent across concurrent VF activity. Missed state transitions can leave waits spinning or notifications suppressed.

## Test/Build Signals
Expected signals are successful VF restart/fatal notifications and correct capability/ring-map payloads consumed by VFs.

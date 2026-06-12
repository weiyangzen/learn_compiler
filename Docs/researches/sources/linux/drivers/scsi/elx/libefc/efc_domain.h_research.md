# Research: sources/linux/drivers/scsi/elx/libefc/efc_domain.h

## Purpose
Declares the domain state-machine API, domain lifecycle functions, domain attach helpers, and frame dispatch entry points implemented in `efc_domain.c`.

## Important APIs/Data Structures
- Lifecycle: `efc_domain_alloc`, `efc_domain_free`, `efc_domain_post_event`.
- Attach: `efc_domain_attach` and `__efc_domain_attach_internal`.
- State handlers for initialization, hardware allocation/attach wait, ready, shutdown, and domain-lost wait states.
- Dispatch hooks: `efc_domain_dispatch_frame` and `efc_node_dispatch_frame`.

## Control Flow
Callers allocate a domain when hardware reports a found record, transition its `drvsm`, post domain events through `efc_domain_post_event`, and free it when shutdown marks `req_domain_free`. Frame dispatch starts at the domain and descends to the node dispatcher.

## Dependencies
Requires `struct efc`, `struct efc_domain`, `struct efc_sm_ctx`, `enum efc_sm_event`, and `struct efc_hw_sequence` from the common libefc headers. It also relies on FC frame constants through the implementation.

## Integration Points
`efc_cmds.c` calls `efc_domain_cb` declared in `efclib.h`, which posts to functions declared here. `efc_fabric.c` calls `efc_domain_attach` after FLOGI/P2P topology resolution. `efc.h` includes this header for all state users.

## Risks
The exported internal-looking `__efc_domain_*` states make it possible for other files to transition into domain states directly; callers must preserve the expected event order. Dispatch functions are declared here, so they are part of the broader libefc frame-ingress contract.

## Test/Build Signals
Compile coverage should ensure each state prototype matches `efc_domain.c`. Runtime state traces should show found, allocation, attach, ready, lost, nports-free, and shutdown events in the expected sequence.

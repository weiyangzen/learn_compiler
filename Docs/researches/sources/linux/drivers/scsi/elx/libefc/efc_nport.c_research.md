# Research: sources/linux/drivers/scsi/elx/libefc/efc_nport.c

## Purpose
Implements physical and NPIV nport allocation, attach, shutdown, lookup, vport specification management, and nport state-machine behavior.

## Important APIs/Data Structures
- Public APIs: `efc_nport_cb`, `efc_nport_alloc`, `efc_nport_free`, `efc_nport_find`, `efc_nport_attach`, `efc_vport_start`, `efc_nport_vport_new`, `efc_nport_vport_del`, `efc_vport_del_all`, `efc_vport_create_spec`.
- State handlers: `__efc_nport_allocated`, `__efc_nport_vport_init`, `__efc_nport_vport_wait_alloc`, `__efc_nport_vport_allocated`, `__efc_nport_attached`, `__efc_nport_wait_shutdown`, and `__efc_nport_wait_port_free`.
- Uses `struct efc_nport` xarray lookup for remote nodes and `struct efc_vport` records to recreate NPIV ports after link events.

## Control Flow
Allocation checks duplicate WWNN/WWPN, initializes refcount/xarray/service parameters, stores the nport on the domain list, and takes a domain reference. Physical nports enter allocated state and attach through domain events. Vports allocate a VPI, either start fabric FDISC to obtain FC_ID or attach a fixed FC_ID, then notify the fabric node and enter attached state.

Shutdown marks the nport as shutting down, clears vport backrefs if needed, sends shutdown to child nodes, waits for all child nodes to free, unregisters the VPI, and frees the nport. Attached state calls backend `tt.new_nport` on entry and `tt.del_nport` on exit.

## Dependencies
Depends on command wrappers in `efc_cmds.c`, node operations in `efc_node.c`, fabric states in `efc_fabric.c`, domain callbacks in `efc_domain.c`, xarray/list/kref APIs, and backend `new_nport`/`del_nport` callbacks.

## Integration Points
Domains own nports and receive `EFC_EVT_ALL_CHILD_NODES_FREE` when the last nport is freed. Domain frame dispatch resolves local D_ID to an nport through `efc_nport_find`. Vport specs are maintained on `efc->vport_list` and started when the domain enters ready state.

## Risks
Reference ownership spans domains, vport specs, child nodes, and frame dispatch; missed `kref_put` or early free can corrupt state. Vport list locking (`vport_lock`) and global libefc locking (`efc->lock`) interact in creation/start/delete paths. The allocation code disables per-port initiator enable when global initiator mode is set, which should be reviewed for intended semantics.

## Test/Build Signals
Build should validate all state prototypes. Runtime coverage should include physical nport attach, NPIV FDISC, fixed-FC_ID vport attach, duplicate vport rejection, link-down vport cleanup, child-node shutdown, VPI unregister completion, and backend nport callbacks.

# Research: sources/linux/drivers/scsi/csiostor/csio_lnode.h

## Purpose
`csio_lnode.h` defines the local FCoE node contract for the driver. It describes physical and NPIV local-port state, FCF records, service parameters, local-node statistics, and the APIs used by hardware, mailbox, SCSI, FC transport, and rnode code to start, stop, discover, notify, and tear down local nodes.

## Important APIs/Data Structures
Core structures are `struct csio_lnode`, `struct csio_fcf_info`, `struct csio_lnode_stats`, `struct csio_lnode_params`, and `struct csio_service_parms`. Important flags include `CSIO_LNF_FIPSUPP`, `CSIO_LNF_NPIVSUPP`, `CSIO_LNF_LINK_ENABLE`, and `CSIO_LNF_FDMI_ENABLE`. Event enums include `enum csio_ln_fc_evt` for FC transport notifications and `enum csio_ln_notify` for hardware-to-lnode notifications.

The header exposes lookup, state, statistics, notification, async-event, FDMI, lifecycle, and initialization functions. Macros classify root, physical, and NPIV lnodes and provide easy access to hardware, parent, flow ID, WWPN, and WWNN.

## Control Flow
The header has no direct execution. Runtime control is implemented in `csio_lnode.c`: hardware events and notifications drive the lnode state machine, lnode APIs issue mailbox commands, and async events update FC transport state. The fields declared here hold the state machine, children, rnodes, pending completions, FC transport handles, FCF data, counters, and service parameters needed by those flows.

## Dependencies
It depends on Linux krefs, timers, workqueues, FC ELS structures, local definitions, and `csio_hw.h`. The dependency on `csio_hw.h` is bidirectional at the conceptual level because `struct csio_hw` owns root/sibling lnodes while lnodes point back to hardware.

## Integration Points
`csio_init.c` embeds `struct csio_lnode` in SCSI host private data and uses the lifecycle functions. `csio_rnode.c` stores remote nodes under `ln->rnhead` and uses lnode identity and counters. `csio_mb.c` uses lnode fields to build FCoE mailbox commands. FC transport support uses `fch_stats`, `fc_vport`, WWNs, and async notifications.

## Risks
`struct csio_lnode` combines state-machine linkage with list membership, so list and state changes must hold the hardware lock. Root, physical, and NPIV semantics determine FCF ownership; misuse can cause reference leaks or premature FCF free. `num_lns`, `num_vports`, rnode lists, and SCSI target counters are shared with scanning and teardown paths. Macros such as `csio_lnode_to_hw(ln) = hw` rely on lvalue behavior and must be used carefully.

## Test/Build Signals
Build should ensure all FC types and lnode APIs match their implementations. Runtime signals include correct lnode state strings, FC host attributes reflecting WWPN/WWNN and link state, NPIV vports attached to the right parent, rnodes counted under the right lnode, port statistics returned through mailbox reads, and lnode exit cleaning child/rnode/FCF/FDMI state.

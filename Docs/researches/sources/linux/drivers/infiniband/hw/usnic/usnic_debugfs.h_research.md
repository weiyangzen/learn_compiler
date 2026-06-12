# Research: sources/linux/drivers/infiniband/hw/usnic/usnic_debugfs.h

## Purpose
This header declares the debugfs hooks used by usNIC module initialization and QP group flow management.

## Important APIs/Data Structures
The public APIs are `usnic_debugfs_init`, `usnic_debugfs_exit`, `usnic_debugfs_flow_add`, and `usnic_debugfs_flow_remove`. The flow APIs take `struct usnic_ib_qp_grp_flow`.

## Control Flow
There is no executable control flow in the header. It defines the call boundary for creating/removing global debugfs directories and per-flow files.

## Dependencies
It includes `usnic_ib_qp_grp.h`, which pulls in the QP group and flow structures required by the function prototypes.

## Integration Points
`usnic_ib_main.c` uses the init/exit declarations during module load/unload. `usnic_ib_qp_grp.c` uses flow add/remove declarations when filters are created and destroyed.

## Risks
Because the header includes the full QP group header, it couples debugfs declarations to a relatively broad set of RDMA, forwarding, and VNIC types. Prototype mismatch with `usnic_debugfs.c` would break builds.

## Test/Build Signals
Successful usNIC compilation verifies the prototypes match the implementation and call sites. Runtime debugfs behavior is tested through the `.c` file paths.

# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/transobj.c

## Purpose
`transobj.c` wraps mlx5 firmware commands for transport objects and implements hairpin queue creation/pairing. It provides helper APIs for transport domains, receive queues, send queues, TIRs, TISs, RQTs, and hairpin objects.

## Important APIs and Data Structures
- Transport domain APIs: `mlx5_core_alloc_transport_domain()` and `mlx5_core_dealloc_transport_domain()`.
- Queue APIs: create/modify/destroy/query RQ and SQ, plus `mlx5_core_query_sq_state()`.
- Indirection and transport APIs: create/modify/destroy TIR, TIS, and RQT.
- Hairpin APIs: `mlx5_core_hairpin_create()`, `mlx5_core_hairpin_destroy()`, and `mlx5_core_hairpin_clear_dead_peer()`.
- Internal hairpin helpers create RQ/SQ objects with hairpin flags, transition them between reset and ready states, and connect peer queue numbers/vHCA IDs.
- Key data structures include `struct mlx5_core_dev`, command input/output buffers, `struct mlx5_hairpin`, and `struct mlx5_hairpin_params`.

## Control Flow
Most object wrappers fill the firmware opcode and object number fields in caller-provided command buffers, execute the command, and return the created ID or query result. Destroy/dealloc functions send best-effort destroy commands and generally do not return errors.

Hairpin creation allocates one `struct mlx5_hairpin` plus arrays for RQNs and SQNs. It creates RQs on the function device, creates SQs on the peer device, then pairs queues by moving peer SQs to ready state with function RQ targets and moving function RQs to ready state with peer SQ targets. Error handling rolls back created queues or reverses state transitions. Destroy unpairs queues, destroys RQs/SQs, and frees memory. `mlx5_core_hairpin_clear_dead_peer()` unpairs/destroys peer SQs and marks the peer as gone so later destroy skips peer SQ destruction.

## Dependencies
The file includes `<linux/mlx5/driver.h>`, `mlx5_core.h`, and `<linux/mlx5/transobj.h>`. It depends on mlx5 command macros and command execution helpers such as `mlx5_cmd_exec()`, `mlx5_cmd_exec_in()`, and `mlx5_cmd_exec_inout()`, plus command layout names for each transport object.

## Integration Points
Ethernet, RDMA, flow steering, and hairpin forwarding code call these wrappers to allocate hardware transport resources. Hairpin objects are commonly used by steering/offload paths that loop traffic between function and peer devices. Queue IDs produced here can be referenced by other mlx5 objects and flow destinations.

## Risks
Caller-provided command buffers must have correct size and context fields before these helpers set opcodes/object numbers. Destroy functions ignore command errors, so callers cannot rely on error propagation. Hairpin rollback must maintain exact state symmetry across function and peer devices; peer disappearance requires `peer_gone` handling to avoid touching dead hardware. Query SQ state allocates a full query buffer and must free it on all paths.

## Test and Build Signals
Build signal is successful compilation against mlx5 command layout definitions. Runtime tests should create/modify/query/destroy RQ, SQ, TIR, TIS, and RQT objects, allocate/deallocate transport domains, create and destroy hairpin queues across two devices or functions, force failures during RQ/SQ creation and pairing, and exercise dead-peer cleanup.

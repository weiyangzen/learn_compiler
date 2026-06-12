# Research: sources/linux/net/bridge/br_mrp_switchdev.c

## Purpose
`br_mrp_switchdev.c` is the switchdev offload adapter for bridge MRP. It translates MRP instance, role, state, and test operations into switchdev objects or attributes and reports whether hardware handled the request, software should back it up, or the operation is unsupported.

## Important APIs and Data Structures
- Instance offload: `br_mrp_switchdev_add()` and `br_mrp_switchdev_del()`.
- Ring offload: `br_mrp_switchdev_set_ring_role()`, `br_mrp_switchdev_send_ring_test()`, and `br_mrp_switchdev_set_ring_state()`.
- Interconnect offload: `br_mrp_switchdev_set_in_role()`, `br_mrp_switchdev_send_in_test()`, and `br_mrp_switchdev_set_in_state()`.
- Port attributes: `br_mrp_port_switchdev_set_state()` and `br_mrp_port_switchdev_set_role()`.
- `enum br_mrp_hw_support` communicates `BR_MRP_HW`, `BR_MRP_SW`, or `BR_MRP_NONE` back to the MRP core.

## Control Flow
- `br_mrp_switchdev_port_obj()` adds or deletes a switchdev object. Success means hardware support; `-EOPNOTSUPP` means software fallback is allowed; other errors mean no usable support.
- Instance add/delete sends `SWITCHDEV_OBJ_ID_MRP` with bridge device origin and ring ports.
- Ring role setup first tries full hardware role offload. If unsupported, it retries with `sw_backup = true` so hardware can assist while software runs the protocol.
- Ring and interconnect test setup add objects when interval is nonzero and delete them when interval is zero.
- Port state and role functions use switchdev attributes, mapping MRP state to `SWITCHDEV_ATTR_ID_PORT_STP_STATE` and MRP role to `SWITCHDEV_ATTR_ID_MRP_PORT_ROLE`.

## Dependencies
- Depends on `CONFIG_NET_SWITCHDEV`, switchdev object/attribute APIs, `br_private_mrp.h`, and `struct br_mrp` port pointers protected by RTNL dereference.
- Without switchdev support, most role/test operations report `BR_MRP_SW`, while simple add/delete/state/port-attr paths return success.

## Integration Points
- `br_mrp.c` calls these functions for every MRP lifecycle, role/state, test, and port state change.
- Hardware drivers receive the generated switchdev objects and attributes and decide whether to offload fully, assist software, or reject.
- Return values directly control whether `br_mrp.c` schedules software delayed-work test generation.

## Risks
- Return semantics differ by operation: object helper maps `-EOPNOTSUPP` to software fallback, but direct add/delete operations return raw switchdev errors.
- Ring role fallback treats `BR_MRP_SW` from the first attempt as a reason to retry with `sw_backup`; interconnect role fallback only retries when the first result is `BR_MRP_NONE`, matching current code but worth preserving deliberately.
- RTNL-protected port dereferences assume the MRP core only calls these helpers when required ports exist.
- Passing interval zero is overloaded as a command to stop hardware test generation.

## Test and Build Signals
- Build with `CONFIG_NET_SWITCHDEV=n` to verify software fallback paths and with switchdev enabled to cover object/attribute calls.
- Use a driver that returns success, `-EOPNOTSUPP`, and other errors to validate `BR_MRP_HW`, `BR_MRP_SW`, and `BR_MRP_NONE` behavior.
- Verify MRP core schedules software tests only when these helpers return software fallback.

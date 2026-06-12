# Research: sources/linux/drivers/hwtracing/stm/stm.h

## Purpose
This private STM header defines framework-internal structures and function prototypes shared by the STM core, policy manager, and protocol drivers.

## Important APIs/data structures
Important structures include `stp_master`, `stm_device`, `stm_output`, `stm_file`, `stm_source_device`, and `stm_protocol_driver`. It declares policy helpers, protocol registration/lookup helpers, STM device lookup helpers, and `stm_data_write()`.

## Control flow
The header has no standalone runtime flow. Its structures define how STM core tracks devices, policies, source links, per-output channel assignments, protocol private state, and protocol callback tables.

## Dependencies
It depends on configfs types and STM public types from included users. It is included by `core.c`, `policy.c`, `p_basic.c`, and `p_sys-t.c`.

## Integration points
Protocol drivers implement `struct stm_protocol_driver` and register it with `stm_register_protocol()`. Policy code uses `stp_policy_node` helpers and exposes protocol-private node storage. STM sources and char files use `struct stm_output` as their assigned master/channel state.

## Risks
The internal structures mix mutexes, spinlocks, RCU pointers, lists, module references, and flexible arrays. Consumers must respect locking and ownership conventions established in `core.c` and `policy.c`. Protocol callbacks may run in different contexts depending on source type, including ftrace paths.

## Test/build signals
Compile coverage across STM core, policy, and protocol modules validates prototypes and layout. Runtime validation comes from successful protocol registration, policy lookup, source linking, and writes through assigned outputs.

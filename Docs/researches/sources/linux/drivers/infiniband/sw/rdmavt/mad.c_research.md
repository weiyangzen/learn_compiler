# Research: sources/linux/drivers/infiniband/sw/rdmavt/mad.c

## Purpose
This file provides rdmavt MAD-agent setup and teardown plus a default MAD processing stub. It lets rdmavt-backed drivers register SMI send agents per port while leaving real MAD processing to low-level drivers.

## Important APIs/Data Structures
Public APIs are `rvt_process_mad()`, `rvt_create_mad_agents()`, and `rvt_free_mad_agents()`. It uses `struct ib_mad_agent`, `struct rvt_dev_info`, `struct rvt_ibport`, per-port `send_agent`, and optional `sm_ah`.

## Control Flow
`rvt_process_mad()` returns `IB_MAD_RESULT_FAILURE` by default. Agent creation loops over ports, registers an SMI MAD agent with `rvt_send_mad_handler()`, stores it in the port, and calls optional driver notification. On failure it unregisters agents already created. Freeing loops over ports, unregisters send agents, destroys SM AHs, clears pointers, and notifies the driver.

## Dependencies
It depends on `rdma/ib_mad.h`, RDMA MAD registration/free helpers, AH destruction, and rdmavt driver callback fields.

## Integration Points
rdmavt driver initialization calls agent creation after device setup, and teardown calls free. Low-level drivers such as hfi1/qib are expected to provide meaningful MAD processing outside this default stub.

## Risks
The default `rvt_process_mad()` always fails; a driver that forgets to override MAD handling will not process management traffic. Agent unwind must mirror successful creation across all ports.

## Test/Build Signals
Signals include successful SMI agent registration on each port, callback notification counts matching port count, send completion freeing MAD buffers, and clean unregister/destroy on teardown.

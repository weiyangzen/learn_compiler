# Research: sources/linux/drivers/infiniband/hw/mthca/mthca_cmd.h

## Purpose
This header defines the mthca firmware command ABI shared by initialization and resource-management code.

## Important APIs/Data Structures
- `MTHCA_MAILBOX_SIZE` fixes command mailbox size at 4096 bytes.
- Command status constants map firmware status bytes to driver errors.
- QP transition constants describe legal firmware state transitions.
- Device capability flags describe supported transport, SRQ, counters, multicast, atomic, memory-window, and path-migration features.
- `struct mthca_mailbox`, `mthca_dev_lim`, `mthca_adapter`, `mthca_init_hca_param`, `mthca_init_ib_param`, and `mthca_set_ib_param` carry command input/output state.
- Prototypes declare the command core, mailbox helpers, and every public command wrapper.

## Control Flow
There is no runtime control flow in the header. It establishes the types and function contracts used by `mthca_cmd.c` and its callers.

## Dependencies
- Includes RDMA verbs for QP states and related types.
- Forward-references mthca device, ICM, and mailbox concepts through declarations used by implementation files.

## Integration Points
- Included by `mthca_main.c`, `mthca_eq.c`, `mthca_cq.c`, `mthca_mad.c`, and other mthca resource files.
- Structures populated from firmware query commands are translated into `struct mthca_limits` and resource table sizes in main/setup code.
- Command prototypes are the internal boundary between high-level driver flows and firmware ABI encoding.

## Risks
- Status and capability values must match firmware documentation; drift causes wrong error handling or missing advertised features.
- Initialization parameter structures collect many base addresses and log sizes, so incomplete population can break HCA bring-up.
- Public command prototypes make ABI changes broad because many resource files depend on them.

## Test/Build Signals
- Compile-time consumers catch missing prototypes or structure field changes.
- Runtime signal is successful firmware initialization and resource state transitions using the declared command wrappers.

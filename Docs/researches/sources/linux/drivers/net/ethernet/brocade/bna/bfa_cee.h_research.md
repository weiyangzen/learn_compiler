# Research: sources/linux/drivers/net/ethernet/brocade/bna/bfa_cee.h

## Purpose
`bfa_cee.h` declares the CEE module interface and state for the BNA driver. It is the public header used by driver code that needs firmware-provided CEE/DCBX/LLDP attributes.

## Important APIs/data structures
- Callback typedefs: `bfa_cee_get_attr_cbfn_t`, `bfa_cee_get_stats_cbfn_t`, and `bfa_cee_reset_stats_cbfn_t`.
- `struct bfa_cee_cbfn` stores callback functions and callback arguments for attribute, stats, and reset-stats operations.
- `struct bfa_cee` stores device context, pending/status fields, callbacks, IOC notifier, caller-visible attribute/stat buffers, DMA buffer descriptors, IOC pointer, and mailbox command objects.
- Public declarations expose memory sizing/claiming, attach, and get-attributes APIs.

## Control flow
The header defines state used by `bfa_cee.c`: attach binds CEE to IOC, memory claim initializes DMA fields, get-attribute sets pending state and queues a mailbox command, and ISR/notification paths complete callbacks.

## Dependencies
It includes `bfa_defs_cna.h` for CEE attribute/stat structures and `bfa_ioc.h` for IOC, DMA, notifier, status, and mailbox definitions.

## Integration points
Consumers allocate or embed `struct bfa_cee`, provide DMA memory sized by `bfa_nw_cee_meminfo`, call attach with a configured IOC, and invoke get-attribute operations with callbacks. The header also ties CEE logic to IOC failure notification through `struct bfa_ioc_notify`.

## Risks
The state structure exposes internal pending flags and DMA pointers, so accidental external mutation can corrupt in-flight mailbox operations. Only `bfa_nw_cee_get_attr` is declared here despite state for stats and reset-stats, indicating partial public exposure in this subset. Callback pointers must remain valid until completion or IOC failure callback.

## Test/build signals
Compile signals are successful inclusion by CEE and BNA files without incomplete types. Runtime signals are correct allocation sizing, successful attach registration, and callback completion with `BFA_STATUS_OK`, `BFA_STATUS_IOC_FAILURE`, or `BFA_STATUS_DEVBUSY` as appropriate.

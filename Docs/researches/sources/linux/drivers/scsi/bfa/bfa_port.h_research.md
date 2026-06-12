# Research: sources/linux/drivers/scsi/bfa/bfa_port.h

## Purpose
`bfa_port.h` declares the physical port and CEE module interfaces used by BFA code. It defines callback types, module state structures, DMA memory access macros, attach/memory/stat/control APIs, and CEE mailbox operation APIs.

## Important APIs/Data Structures
- `bfa_port_stats_cbfn_t` and `bfa_port_endis_cbfn_t` are asynchronous completion callbacks for port stats and enable/disable operations.
- `struct bfa_port_s` stores device/IOC/trace pointers, message tag, stats busy state, stats mailbox, stats callback and argument, stats status, reset timestamp, stats DMA buffer, enable/disable pending state, enable/disable mailbox and callback, IOC notification element, PBC/D-port flags, and memory segment descriptor.
- `BFA_MEM_PORT_DMA(__bfa)` locates the port module DMA segment inside the top-level BFA modules aggregate.
- Port APIs include attach, IOC notification, get stats, clear stats, enable, disable, memory sizing, memory claiming, and D-port flag update.
- CEE callback types cover get-attributes, get-stats, and reset-stats completions.
- `struct bfa_cee_cbfn_s` stores callback functions and arguments for the three CEE operations.
- `struct bfa_cee_s` stores device pointer, pending flags, statuses, callback bundle, IOC notification, trace pointer, attribute/stat pointers, DMA descriptors, IOC pointer, three mailbox commands, and memory segment descriptor.
- `BFA_MEM_CEE_DMA(__bfa)` locates the CEE DMA segment in the BFA module aggregate.

## Control Flow
This header declares asynchronous, mailbox-backed operations. Callers attach a port or CEE instance to an IOC, claim DMA memory, then issue operations that return immediate `bfa_status_t` values for submission success or rejection. Completion is delivered later through the saved callbacks. IOC notification hooks allow implementations to fail outstanding operations when the controller is disabled or failed.

## Dependencies
The header includes `bfa_defs_svc.h`, `bfa_ioc.h`, and `bfa_cs.h`. Those headers provide service data structures such as port stats and CEE attributes/stats, IOC mailbox and notification definitions, status codes, boolean types, DMA structures, and memory segment descriptors.

## Integration Points
- `bfa_port.c` implements all declared port and CEE APIs.
- `bfa_modules.h` embeds `struct bfa_port_s port` and `struct bfa_cee_s cee` in `struct bfa_modules_s`.
- The IOC dependency is explicit through `struct bfa_ioc_s *ioc`, `struct bfa_ioc_notify_s`, and `struct bfa_mbox_cmd_s` fields.
- DMA memory aggregation is integrated through `BFA_MEM_PORT_DMA()` and `BFA_MEM_CEE_DMA()` macros.

## Risks
- Both modules expose pending flags and callback pointers as raw structure fields, so implementation code must maintain consistent ownership and clearing rules.
- The structures embed mailbox commands directly, limiting each operation class to one in-flight command unless the implementation adds queuing.
- Callbacks carry opaque `void *` arguments; type safety is enforced only by caller discipline.
- `pbc_disabled` and `dport_enabled` are local guards in port state. Their correctness depends on other code updating them through the declared or direct structure access paths.

## Test/Build Signals
Build validation should ensure service definitions, IOC definitions, and implementation prototypes remain synchronized. Runtime signals include correct DMA memory claiming through the macros, successful attach to IOC mailbox/notification systems, proper immediate status returns for busy/failure states, callback delivery for all port and CEE operations, and failed completions on IOC disabled/failed notifications.

# Research: sources/linux/drivers/net/ethernet/amd/pds_core/core.h

## Purpose
`core.h` is the internal contract for the AMD/Pensando core driver. It centralizes constants, private driver structures, state flags, doorbell helpers, and cross-file prototypes used by `main.c`, `core.c`, `adminq.c`, `auxbus.c`, `dev.c`, `devlink.c`, `debugfs.c`, and `fw.c`.

## Important APIs/Data Structures
The key private structure is `struct pdsc`, which owns PCI identity, BAR mappings, firmware status, workqueue/timer state, devlink health state, device identity, interrupt metadata, devcmd/adminq locks, MMIO register pointers, AdminQ/NotifyQ QCQs, VIF type status, and reset work. Queue-related structures include `struct pdsc_queue`, `struct pdsc_cq`, `struct pdsc_qcq`, `struct pdsc_q_info`, and `struct pdsc_intr_info`. VF and VIF state are represented by `struct pdsc_vf` and `struct pdsc_viftype`.

The header declares lifecycle, AdminQ, devcmd, devlink, debugfs, firmware, notifier, auxbus, queue, and interrupt APIs. It also defines `enum pdsc_state_flags` for firmware-dead, driver-init, and driver-stop transitions, and `pds_core_dbell_ring()` plus doorbell bit macros for queue doorbells.

## Control Flow
This header does not implement high-level control flow, but it defines the interfaces through which control moves: `main.c` probes and calls setup/start; `core.c` allocates queues and handles recovery; `adminq.c` processes queue completions; `dev.c` handles direct device commands; `devlink.c` and `fw.c` expose management operations; `auxbus.c` creates client devices; `debugfs.c` creates diagnostics.

## Dependencies
It includes Linux debugfs and devlink headers plus PDS interface headers: `pds_common.h`, `pds_core_if.h`, `pds_adminq.h`, and `pds_intr.h`. Those external headers define firmware command formats, status codes, queue types, interrupt register helpers, and VIF type constants used throughout the module.

## Integration Points
Every C file in the `pds_core` object list includes this header. Because most prototypes and private structs are here, changes to field names or struct layout affect the whole module. The header also provides exported symbol declarations used by client-facing code such as AdminQ forwarding and notification registration.

## Risks
The header exposes broad mutable internals across all module files, so unrelated changes can create tight coupling. State flags and refcount fields have concurrency meaning that is not enforced by the type system. Doorbell bit construction must match firmware ABI exactly; mistakes in shifts or masks would affect all queue submissions.

## Test/Build Signals
The primary signal is successful compilation of all `pds_core-y` objects against this header. Runtime validation comes indirectly through probe, setup, AdminQ, devlink, debugfs, firmware update, and auxiliary-device operations using the declared structures consistently.

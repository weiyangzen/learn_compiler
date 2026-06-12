# Research: sources/linux/drivers/net/ethernet/cavium/liquidio/octeon_device.h

## Purpose
`octeon_device.h` defines the central LiquidIO device model and public APIs for Octeon PCI devices. It names supported chip/device IDs, device states, interrupt masks, BAR/window structures, dispatch table records, console state, chip function callbacks, firmware information, SR-IOV/VF-representor state, IOQ interrupt vectors, and the exported routines used by PF/VF, console, DROQ, and queue code.

## Important APIs/Data Structures
- Chip and revision constants: CN66xx, CN68xx, CN23xx PF, and CN23xx VF identifiers.
- Device-state constants from `OCT_DEV_BEGIN_STATE` through `OCT_DEV_IN_RESET` and `OCT_DEV_STATE_INVALID`.
- `struct octeon_dispatch` and `struct octeon_dispatch_list` define opcode dispatch storage.
- `struct octeon_mmio`, `struct octeon_reg_list`, and CSR macros describe BAR mappings and direct MMIO access.
- `struct octeon_fn_list` is the chip-specific callback table for queue register setup, mailbox setup/free, reset, BAR1 programming, interrupts, and IO queue enable/disable.
- `struct octeon_sriov_info`, `struct octeon_ioq_vector`, `struct lio_vf_rep_list`, and `struct lio_devlink_priv` hold virtualization and devlink integration state.
- `struct octeon_device` aggregates PCI identity, chip config, queues, dispatch, consoles, firmware info, work items, MSI-X state, mailbox, link stats, devlink/eswitch state, and private flags.
- Public APIs cover device allocation/registration, dispatch management, core init, lookup, PCI memory access, console/firmware functions, queue setup, config retrieval, IOQ vector allocation, IRQ acknowledge, and private flag helpers.

## Control Flow
The header itself has inline control only in `lio_get_priv_flag()` and `lio_set_priv_flag()`. Its state constants are used by initialization and teardown state machines. Its function prototypes describe the call graph used by probe paths: allocate/register device, map/configure hardware, initialize dispatch/queues/consoles, run NIC setup, and later unwind.

## Dependencies
- Includes Linux interrupt and devlink headers.
- Uses types from other LiquidIO headers included by compilation units, such as `struct octeon_droq`, `struct octeon_instr_queue`, `struct octeon_config`, `struct oct_link_stats`, and mailbox types.
- Depends on `octeon_config.h`/`liquidio_common.h` constants for array sizes and ABI structures.

## Integration Points
- Included by almost every LiquidIO source file in this work item.
- `lio_vf_main.c` drives the `octeon_device` lifecycle and uses status, function table, queue arrays, and SR-IOV handshake fields.
- `lio_vf_rep.c` reads switchdev/SR-IOV state and stores representor netdevs in `vf_rep_list`.
- `octeon_device.c` implements most prototypes and manipulates core fields.
- `octeon_console.c` uses console and firmware fields, while `octeon_droq.c` uses DROQ arrays and dispatch structures.

## Risks
- `struct octeon_device` is a broad shared ownership structure; field changes can break many modules or firmware-facing behavior.
- State constants and teardown switch cases must remain synchronized; inserting/reordering states requires auditing cleanup paths.
- Array sizes derive from config macros; increasing them can enlarge the device structure substantially.
- Function-table callbacks must be initialized before generic code calls them, or probe will fault.
- Devlink eswitch and VF representor fields are PF-oriented but reside in the common structure, so VF paths must avoid assuming they are populated.

## Test/Build Signals
- Any change should build all LiquidIO PF/VF objects.
- Smoke tests should cover device probe, queue setup, interrupt allocation, mailbox setup, console init, and remove/unwind.
- Static analysis should check callback initialization before use and array indexing for IQ/OQ/VF limits.

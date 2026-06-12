# Research: sources/linux/drivers/net/ethernet/cavium/liquidio/octeon_device.c

## Purpose
`octeon_device.c` implements shared Octeon device management for LiquidIO. It owns the global device table, allocates the composite `struct octeon_device` memory block, retrieves/verifies chip configuration, tracks adapter reference counts and firmware state, initializes IQ/OQ scaffolding, manages opcode dispatch registrations, handles core-driver initialization messages, exposes queue sizing, performs indirect PCI window reads/writes, checks device memory readiness, and acknowledges interrupts.

## Important APIs/Data Structures
- Global arrays: `octeon_device[]`, `adapter_refcounts[]`, `adapter_fw_states[]`, and `core_setup[]`.
- `octeon_init_device_list()`, `octeon_allocate_device()`, and `octeon_free_device_mem()` manage device table entries and composite allocation.
- `octeon_register_device()` and `octeon_deregister_device()` maintain per-adapter reference counts shared by functions on the same bus/device.
- `oct_get_config_info()` and `octeon_get_conf()` retrieve chip-specific default config objects.
- `octeon_setup_instr_queues()` and `octeon_setup_output_queues()` create the initial IQ and DROQ.
- Dispatch APIs include `octeon_init_dispatch_list()`, `octeon_delete_dispatch_list()`, `octeon_get_dispatch()`, and `octeon_register_dispatch_fn()`.
- `octeon_core_drv_init()` consumes firmware core-ready messages and updates app mode, firmware capabilities, PKIND, board info, and device state.
- `lio_pci_readq()` and `lio_pci_writeq()` serialize indirect PCI window access with `pci_win_lock`.

## Control Flow
Driver initialization calls `octeon_init_device_list()` to clear the device table and set config type. Probe paths allocate a device by finding a free slot, allocating one contiguous vmalloc block for `octeon_device`, private data, chip config data, and dispatch table, then initializing locks and device name.

Queue setup obtains descriptor counts and buffer sizes from the active chip config, allocates queue structures, initializes queue zero, and updates queue counts. Dispatch initialization clears the hash table and request-type free functions; registrations either fill the primary hash slot or add a collision entry to the linked list.

When firmware sends core-driver initialization, `octeon_core_drv_init()` validates state, records app mode/capabilities/PKIND, updates existing IQ PKINDs, stores board information from the receive buffer, byte-swaps setup data, moves state to `OCT_DEV_CORE_OK`, and frees the receive buffers.

Indirect PCI memory access writes high/low address windows in the required order under a spinlock. DDR readiness loops through `octeon_mem_access_ok()` until reset bits indicate memory is accessible or timeout expires. `lio_enable_irq()` acknowledges DROQ/IQ processed counts and requests interrupt resend on CN23xx.

## Dependencies
- Linux PCI, vmalloc, netdevice logging, spinlock, cpumask, atomic, and IO accessor APIs.
- LiquidIO config/chip headers for default configurations and register definitions.
- IQ, DROQ, response-manager, mailbox, and network helpers declared in adjacent LiquidIO headers.

## Integration Points
- VF and PF probe code call allocation, queue setup, dispatch setup, state strings, queue size accessors, and PCI helpers.
- `octeon_droq.c` uses dispatch lookup and argument APIs to route slow-path receive packets.
- Console and firmware paths use memory access readiness and indirect PCI memory helpers.
- Chip-specific setup fills `oct->fn_list`, which this file later calls for queue register setup and interrupt behavior.

## Risks
- Device allocation packs multiple typed regions into one vmalloc block; alignment calculations must remain correct for all embedded structures.
- `octeon_free_device_mem()` decrements `octeon_device_count` without taking `octeon_devices_lock`, so lifetime must be externally serialized.
- Dispatch registration checks for duplicates outside the initial lock, leaving a narrow race if registrations are concurrent.
- Queue setup initializes only queue zero in these shared helpers; callers that expect all queues must create the rest elsewhere.
- PCI window access ordering is hardware-sensitive; simplifying reads/writes can break indirect CSR transactions.

## Test/Build Signals
- Build PF and VF LiquidIO objects because both consume these exported symbols.
- Initialization tests should confirm device IDs map to the expected config, queue zero is allocated, dispatch registration/lookup works with collisions, and core init updates app/board/PKIND state.
- Runtime logs for state strings, core app name, queue sizes, and memory readiness are useful smoke signals.
- Error-injection tests should cover allocation failure, duplicate dispatch registration, invalid chip IDs, and DDR timeout.

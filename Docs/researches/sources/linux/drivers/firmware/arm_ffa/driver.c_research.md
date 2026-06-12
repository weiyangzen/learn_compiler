# Research: sources/linux/drivers/firmware/arm_ffa/driver.c

## Purpose

This file implements the Arm FF-A interface driver. It negotiates FF-A firmware version and transport, maps RX/TX buffers, discovers partitions, registers FF-A devices, exposes FF-A operations to clients, handles direct and indirect messaging, memory share/lend/reclaim operations, and optional notification/interrupt support.

## Important APIs/Data Structures

- `struct ffa_drv_info` is the global driver state: FF-A version, local VM ID, RX/TX buffers and locks, feature flags, partition xarray, notifier hash, per-CPU IRQ state, and notification workqueues.
- `ffa_value_t` calls are issued through global `invoke_ffa_fn`, initialized by the transport layer.
- `ffa_drv_ops` aggregates `ffa_info_ops`, `ffa_msg_ops`, `ffa_mem_ops`, `ffa_cpu_ops`, and `ffa_notifier_ops` passed to every registered FF-A device.
- Partition discovery uses `struct ffa_partition_info`, `ffa_partition_probe()`, and either RX-buffer or register-based `PARTITION_INFO_GET` paths.
- Memory operations use `struct ffa_mem_ops_args`, scatterlists, FF-A memory region descriptors, fragment transmit helpers, and global handles.
- Notification support uses `struct notifier_cb_info`, `struct ffa_dev_part_info`, FF-A notification bitmaps, and per-CPU interrupt handlers.

## Control Flow

- `ffa_init()` initializes the transport, allocates driver state, checks firmware version, gets the local VM ID, chooses RX/TX buffer size from `FFA_FEATURES`, allocates and maps buffers, initializes feature flags, sets up notifications, and registers partitions.
- Partition setup registers a bus notifier for old FF-A versions without UUIDs, probes all partitions, creates `ffa_device` instances, records partition callback metadata in an xarray, marks 32-bit execution partitions, and adds the host partition if absent.
- Messaging APIs send direct request/response calls, indirect `MSG_SEND2` through the TX buffer, and v1.2 direct request2/response2 when supported.
- Memory share/lend builds FF-A memory descriptors, sends the first and subsequent fragments, handles pause/resume, and records the returned global handle; reclaim issues `FFA_MEM_RECLAIM`.
- Notification setup checks feature support, optionally creates a notification bitmap, maps schedule-receiver and notification-pending interrupts, installs per-CPU IRQ handlers and CPU hotplug callbacks, then dispatches callbacks from workqueue context.
- `ffa_exit()` reverses initialization by cleaning notifications, unregistering partitions, unmapping RX/TX buffers, freeing pages, and freeing driver state.

## Dependencies

- Depends on the FF-A public header for protocol constants, device structures, memory descriptors, ops tables, and helper macros.
- Depends on the local FF-A bus for device registration and cleanup.
- Depends on SMCCC transport initialization from `common.h` and `smccc.c`.
- Uses kernel facilities for ACPI/OF IRQ mapping, CPU hotplug, per-CPU IRQs, workqueues, xarray, hashtable, scatterlists, UUID handling, DMA-like physical addresses, mutexes, and rwlocks.

## Integration Points

- Provides the `struct ffa_ops` consumed by FF-A client drivers through each `struct ffa_device`.
- Registers discovered partitions on the `arm_ffa` bus, allowing UUID-based client binding.
- Integrates with secure monitor or hypervisor firmware through FF-A SMC/HVC calls.
- Notification callbacks let partition drivers receive schedule-receiver events, normal notification bits, and framework RX-buffer-full messages.
- Memory share/lend/reclaim operations integrate FF-A-managed memory ownership transfer with kernel scatterlist users.

## Risks

- Version negotiation and feature probing decide protocol layout details; using v1.1/v1.2 fields against v1.0 firmware would corrupt parsing.
- RX and TX buffers are shared global resources protected by mutexes; missing locking would corrupt concurrent partition info, message, or memory operations.
- Memory descriptor fragmentation is sensitive to buffer size, scatterlist lengths, page counts, and handle propagation.
- Notification handling mixes IRQ context, per-CPU work, xarray partition state, and callback hashes; unregister races require lock discipline.
- The host partition setup can return after registering a device but before fully enabling callbacks; cleanup must account for partial initialization.

## Test/Build Signals

- Build signal: `CONFIG_ARM_FFA_TRANSPORT` with SMCCC support should resolve all FF-A bus and transport symbols.
- Runtime initialization signals include firmware version logs, successful VM ID discovery, RX/TX map success, and partition device creation.
- Feature signals include availability of native memory ops, direct request2 support, notification bitmap creation, and mapped FF-A interrupts.
- Failure signals include `-EOPNOTSUPP` from transport init, incompatible version errors, RX/TX map failure, no partitions found, or notification setup fallback.

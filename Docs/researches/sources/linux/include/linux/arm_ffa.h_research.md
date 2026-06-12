# Research: sources/linux/include/linux/arm_ffa.h

## Purpose
This header defines the Linux bus, device, protocol constants, memory descriptors, and operation vectors for ARM Firmware Framework for Arm A-profile (FF-A) transport.

## Important APIs and Data Structures
Function ID macros such as `FFA_SMC_32()`, `FFA_SMC_64()`, and `FFA_FN_NATIVE()` build SMCCC function IDs for FF-A calls. The file defines FF-A calls from version/features and RX/TX mapping through direct messages, memory share/lend/donate/reclaim, notifications, secondary entry registration, permissions, and console logging. `struct ffa_device`, `struct ffa_driver`, and `struct ffa_device_id` form the FF-A bus binding model. `struct ffa_partition_info` describes discovered partitions and properties. Direct message payloads use `struct ffa_send_direct_data` and `struct ffa_send_direct_data2`. Memory sharing uses `struct ffa_mem_region`, `struct ffa_mem_region_attributes`, `struct ffa_composite_mem_region`, `struct ffa_mem_region_addr_range`, and `struct ffa_mem_ops_args`. Operation vtables are grouped into `ffa_info_ops`, `ffa_msg_ops`, `ffa_mem_ops`, `ffa_cpu_ops`, `ffa_notifier_ops`, and top-level `struct ffa_ops`.

## Control Flow
The bus helpers register/unregister FF-A devices and drivers when `CONFIG_ARM_FFA_TRANSPORT` is reachable; otherwise registration stubs return failure or null. Clients bind through `ffa_driver`, inspect partition properties with inline helpers, send direct or indirect messages through `msg_ops`, manage memory transactions through `mem_ops`, run vCPUs through `cpu_ops`, and register notifications through `notifier_ops`. Inline memory helpers calculate descriptor sizes and offsets differently for FF-A 1.0, 1.1, and 1.2.

## Dependencies
It depends on `linux/bitfield.h`, `linux/device.h`, `linux/module.h`, `linux/types.h`, and `linux/uuid.h`, and it assumes SMCCC macros are visible to construct FF-A function IDs. Memory operations refer to `struct scatterlist`; bus integration uses `struct bus_type`, `struct module`, and the Linux driver core.

## Integration Points
The header integrates secure partitions, trusted services, FF-A transport drivers, Linux device-driver binding, memory sharing/lending with secure worlds or VMs, direct request/response messaging, notification delivery, and CPU run calls. `module_ffa_driver()` provides the standard module registration pattern.

## Risks
Descriptor layouts are version-sensitive; using a 1.1/1.2 offset or endpoint-memory descriptor size against a 1.0 endpoint corrupts protocol buffers. Native-width function selection depends on `CONFIG_64BIT`, while a device may be marked `mode_32bit`, so callers must use the right call form. Memory handles, permissions, and borrower flags are security-critical. Disabled transport stubs can make clients compile but fail at runtime with `-EINVAL` or null devices.

## Test and Build Signals
Build signals include configurations with reachable and unreachable `CONFIG_ARM_FFA_TRANSPORT`. Runtime signals include FF-A version negotiation, partition discovery by UUID, FF-A driver probe/remove, direct message round trips, memory share/lend/reclaim tests across supported protocol versions, and notification callback registration/delivery.

# Research: sources/linux/drivers/scsi/isci/scu_remote_node_context.h

## Purpose
`scu_remote_node_context.h` declares the hardware memory layout for SCU remote node contexts. The driver fills these structures in host memory and posts them to controller SRAM so the SCU can open connections to SAS or SATA/STP remote devices.

## Important APIs and Data Structures
`struct ssp_remote_node_context` is the main layout. It contains the 12-bit remote node index, remote-node port width, logical port index, nexus-loss timer enable, validity and context-type bits, remote SAS address low/high words, function number, arbitration wait values, connection occupancy and inactivity timeouts, and open-address-frame fields such as connection rate, features, source zone group, and compatibility features.

`struct stp_remote_node_context` is a placeholder with eight `u32` words. `union scu_remote_node_context` overlays the SSP and STP views and is the type used by `isci_host.remote_node_context_table`.

## Control Flow
The header has no executable flow. Runtime flow is driven by `remote_node_context.c`, which zeroes one or more union entries, populates the `ssp` view, sets `is_valid`, and posts context commands. Invalidation clears `is_valid` before posting an invalidate command.

## Dependencies
The header relies on Linux integer types being available through included driver headers. It is otherwise self-contained. Its bitfield order and word layout are implicitly dependent on the compiler and target ABI used by the kernel for this driver.

## Integration Points
`remote_node_context.c` writes these fields using data from `isci_remote_device`, `domain_device`, `isci_port`, and `isci_host.user_parameters`. The populated context is posted by SCU context commands declared in `scu_task_context.h`. Request task contexts later refer to the same remote-node index in `struct scu_task_context.remote_node_index`.

## Risks
This file is a hardware ABI. Bitfield layout, reserved fields, and word ordering must match SCU expectations. The STP context is only a placeholder, while the implementation fills the SSP layout for SATA-related remote nodes as well; changing that requires hardware documentation review. SAS address endian conversion is handled by the caller, so this structure does not protect against address byte-order mistakes.

## Test and Build Signals
Build validation should catch structure definition conflicts and type availability. Runtime signals include successful RNC post completions, correct SAS address targeting, stable link bring-up, and correct timeout behavior for SSP versus STP devices. Hardware diagnostics that dump RNC SRAM can be compared against the fields declared here.

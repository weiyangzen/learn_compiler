# Research: sources/linux/drivers/scsi/3w-sas.h

## Purpose

`3w-sas.h` defines the register map, firmware command ABI, ioctl structures, event records, compatibility records, queue limits, and per-adapter state for the `3w-sas.c` 3ware 9750 SAS/SATA RAID driver. It is the protocol and state-layout header for the Liberator-generation controller interface.

## Important APIs and Data Structures

The header exposes macros and data structures rather than callable functions. Key register constants describe Liberator MMIO offsets such as `TWL_STATUS`, `TWL_HIBDB`, `TWL_HISTAT`, `TWL_HIMASK`, `TWL_HOBDB`, `TWL_HOBDBC`, `TWL_SCRPD3`, `TWL_HIBQPL/H`, and `TWL_HOBQPL/H`. Status and doorbell bits include valid, attention, response, overrun, reset, ready, controller error, and pull-mode flags.

Command and protocol constants cover `TW_OP_INIT_CONNECTION`, `TW_OP_GET_PARAM`, `TW_OP_SET_PARAM`, `TW_OP_EXECUTE_SCSI`, AEN codes, request states, firmware compatibility values, queue sizes, limits, ioctl pass-through code, parameter table ids, and selected firmware error codes.

Important macros include opcode/SGL encoders, `TW_RESID_OUT`, `TW_NOTMFA_OUT`, `TW_REQ_LUN_IN`, `TW_LUN_OUT`, register address helpers, interrupt mask/unmask helpers, doorbell clear, soft reset, `TW_PRINTK`, `TW_COMMAND_SIZE`, `TW_LIBERATOR_MAX_SGL_LENGTH`, and `TW_CPU_TO_SGL`.

Important structures include `TW_SG_Entry_ISO`, `TW_Command`, `TW_Command_Apache`, `TW_Command_Apache_Header`, `TW_Command_Full`, `TW_Initconnect`, `TW_Event`, `TW_Ioctl_Driver_Command`, `TW_Ioctl_Buf_Apache`, `TW_Param_Apache`, `TW_Compatibility_Info`, and `TW_Device_Extension`.

## Control Flow

The header guides `3w-sas.c` control flow through register and state definitions. Probe and reset use `TWL_MASK_INTERRUPTS`, `TWL_UNMASK_INTERRUPTS`, `TWL_CLEAR_DB_INTERRUPT`, `TWL_SOFT_RESET`, and scratchpad readiness bits to bring the controller into a known state.

Command execution uses `TW_Command_Full` and `TW_Command_Apache` layouts to build execute-SCSI and firmware parameter commands. The request id and LUN are encoded into firmware fields with `TW_REQ_LUN_IN`, while interrupt response parsing uses `TW_NOTMFA_OUT` to distinguish normal responses from sense-buffer MFA returns and `TW_RESID_OUT` to extract request ids.

The device-extension fields define request allocation and completion flow. `free_queue`, `state`, `srb`, command packet arrays, sense buffer arrays, counters, flags, event queue, ioctl wait state, compatibility info, and `online` are all used by the C file during queueing, interrupts, reset, sysfs reads, ioctl pass-through, probe, remove, and shutdown.

## Dependencies

The header assumes kernel definitions for `dma_addr_t`, `u32`, SCSI and PCI structs, wait queues, mutexes, and MMIO helpers are available in the translation unit. It uses `#pragma pack(1)` around firmware structures, so compiler support for that packing model is required.

The firmware ABI dependency is strong: structure size, field offsets, and queue register semantics must match the 9750 controller firmware. It also assumes the controller and platform support 64-bit DMA in normal use, matching the C file's DMA mask requirement.

## Integration Points

`TW_Device_Extension` is embedded in `struct Scsi_Host` private data and is the shared state object across the driver. `TW_Ioctl_Buf_Apache` is the user-visible character-device pass-through buffer. `TW_Event` and `TW_Compatibility_Info` are exposed through sysfs binary files, making their binary layout part of the driver/user-space interface.

Register macros integrate directly with MMIO `readl`/`writel` calls. Command structs integrate with coherent DMA allocations that the controller reads and writes. Error constants and the severity table integrate with SCSI sense handling and printk diagnostics.

## Risks

The interrupt macros are written with an `x` parameter but reference `tw_dev` internally. They work only in call sites where a local `tw_dev` variable exists, making them fragile to refactoring.

`TW_SG_Entry_ISO` uses `dma_addr_t` for both address and length. This is part of the firmware layout here, but it makes structure size architecture-dependent and must remain consistent with the controller's expected ISO SGL format.

The firmware structures are packed and contain flexible array data for ioctls and parameters. Any field type or packing change affects DMA and user-space ABI compatibility.

The header defines `twl_aen_severity_table` as a static object in a header. That is safe for the current single including C file but would duplicate storage if included elsewhere.

## Test and Build Signals

Build validation should confirm that `3w-sas.c` compiles without packed-structure, pointer-width, or DMA type warnings and that all register macros resolve in their current call-site scope.

Runtime validation should show successful reset/initconnection, successful posting and reposting of sense buffers, correct extraction of request ids from response entries, working sysfs binary reads for AEN and compatibility records, and successful firmware pass-through ioctl buffers using `TW_Ioctl_Buf_Apache`.

Architecture-sensitive validation should include checking command and SGL sizes on the target build configuration, because `dma_addr_t` width controls several firmware-visible structure dimensions.

# Research: sources/linux/drivers/scsi/mpt3sas/mpi/mpi2.h

## Purpose

This header defines the message-independent MPI v2.x protocol surface used by the MPT3SAS driver family. It provides version constants, IOC state and status values, system-interface register layout, request/reply descriptor formats, message function codes, standard request/reply headers, LUN helpers, and MPI/IEEE scatter-gather element definitions.

The file is a firmware ABI contract. It is not executable control logic; its value is in exact struct layouts, bit masks, constants, and compatibility aliases for MPI 2.0, 2.5, and 2.6 devices.

## Important APIs and Data Structures

- Version definitions include `MPI2_VERSION`, `MPI25_VERSION`, `MPI26_VERSION`, `MPI2_VERSION_02_00`, `MPI2_VERSION_02_05`, `MPI2_VERSION_02_06`, and `MPI2_HEADER_VERSION`.
- IOC state and fault constants include reset, ready, operational, fault, coredump, state masks/shifts, and product-specific fault ranges.
- `MPI2_SYSTEM_INTERFACE_REGS` maps the controller system interface registers: doorbell, write sequence, host diagnostic, interrupt status/mask, reply queue indexes, host controlled boot fields, scratchpads, and request descriptor post registers.
- Request descriptor structures include default, high-priority, SCSI I/O, SCSI target, RAID accelerator, MPI 2.5 fast-path SCSI I/O, MPI 2.6 PCIe encapsulated, and the `MPI2_REQUEST_DESCRIPTOR_UNION`.
- Reply descriptor structures include default, address reply, SCSI I/O success, target assist success, target command buffer, RAID accelerator success, fast-path success, PCIe encapsulated success, and `MPI2_REPLY_DESCRIPTORS_UNION`.
- Message function constants enumerate firmware commands such as SCSI I/O, task management, IOC init/facts, config, port enable, event notification/ack, firmware download/upload, RAID action, SMP passthrough, SAS IO unit control, SATA passthrough, diagnostic buffer operations, NVMe encapsulated, and MCTP passthrough.
- IOC status constants cover common, config, SCSI, EEDP, target, SAS SMP, diagnostic, and RAID accelerator result codes plus log-info flags and log-info type masks.
- `MPI2_REQUEST_HEADER`, `MPI2_DEFAULT_REPLY`, `MPI2_VERSION_STRUCT`, and `MPI2_VERSION_UNION` provide common message header and version layouts.
- SGE definitions cover MPI simple, chain, transaction, transaction/simple unions, MPI SGE unions, IEEE simple and chain elements, MPI 2.5 IEEE chain, and combined MPI/IEEE SGE unions.
- SGE helper macros set and retrieve flags, lengths, chain offsets, IEEE flags, IEEE lengths, address-space flags, and SGL type fields.

## Control Flow

There is no runtime control flow in this header. Compile-time inclusion makes the constants and packed ABI-style structures available to C files that communicate with MPI v2 firmware.

At runtime, driver code uses the definitions in several recurring sequences. MMIO paths map controller registers with `MPI2_SYSTEM_INTERFACE_REGS` and register-offset constants. Request paths fill one of the descriptor/header structures, assign a `MPI2_FUNCTION_*` code, build an SGL using the SGE structs/macros, and post the request to firmware. Completion paths inspect reply descriptors, mask `IOCStatus` with `MPI2_IOCSTATUS_MASK`, check `MPI2_IOCSTATUS_FLAG_LOG_INFO_AVAILABLE`, and decode function-specific status.

The SGE macros encode flags in the high byte of `FlagsLength` and lengths in the low 24 bits. Chain and IEEE variants use their own masks and shifts, so callers must select the correct macro family for the SGL type negotiated by the surrounding message.

## Dependencies

- Relies on base integer typedefs such as `U8`, `U16`, `U32`, and `U64`, which are expected to be provided by surrounding MPT/MPI headers before or with this file.
- Depends on C compiler struct layout matching the firmware ABI; field order and widths are significant.
- Consumed by other MPI v2 headers and `mpt3sas` source files that define command-specific messages, config pages, queues, and controller initialization.
- The constants mirror firmware specification values for Broadcom/LSI Fusion-MPT MPI 2.x controllers.

## Integration Points

- Included by MPT3SAS MPI headers that build higher-level SCSI, SAS, RAID, config, IOC, and tool message structures.
- Used by base driver code for controller doorbell/register access, reset handling, interrupt masking, reply queue management, and request descriptor posting.
- Used by I/O construction paths for SCSI, RAID accelerator, fast-path, PCIe/NVMe encapsulated, and target-mode descriptors.
- Used by error handling and logging paths to decode IOC status and IOC log information.
- Used by DMA/SGL construction code to produce firmware-readable scatter-gather lists.

## Risks

- This is an ABI header: changing field sizes, order, masks, or numeric constants can break communication with firmware even if the code still compiles.
- MPI 2.0, 2.5, and 2.6 symbols coexist. Using an `MPI25_` or `MPI26_` structure or flag with unsupported hardware can produce invalid requests.
- Several macros perform read-modify-write updates on SGE fields. Callers must initialize fields correctly first or stale bits can remain set.
- The SGE length masks reserve only 24 bits for simple element lengths; callers must respect segment size limits and chain larger payloads correctly.
- MMIO register offsets and bit definitions are hardware-facing. Incorrect use can affect reset, interrupt, or descriptor-post behavior.
- Endianness is not handled by this header. Callers must still use the correct CPU-to-firmware conversions around multi-byte fields.

## Test and Build Signals

- Compile coverage should include all driver files that include `mpi2.h` directly or indirectly, catching missing typedefs and struct-name conflicts.
- ABI-sensitive tests should verify expected sizes and offsets for key structures such as `MPI2_SYSTEM_INTERFACE_REGS`, request descriptors, reply descriptors, `MPI2_REQUEST_HEADER`, `MPI2_DEFAULT_REPLY`, and SGE variants.
- Runtime smoke tests should cover controller initialization, doorbell/reset handling, request posting, reply descriptor parsing, and SGL-based I/O.
- Hardware or emulator testing across MPI 2.0, 2.5, and 2.6-capable controllers is important because this header intentionally contains generation-specific variants.

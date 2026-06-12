# Research: sources/linux/drivers/message/fusion/lsi/mpi.h

## Purpose
`mpi.h` is the common LSI Fusion MPT Message Passing Interface header. It defines product-independent MPI version values, IOC states, PCI system-interface register offsets, message function codes, scatter-gather element layouts and macros, standard request/reply headers, IOC status codes, and log-info categories used by the Fusion driver family.

## Important APIs and Data Structures
- Version macros: `MPI_VERSION_MAJOR`, `MPI_VERSION_MINOR`, `MPI_VERSION`, `MPI_VERSION_01_00` through `MPI_VERSION_01_05`, and `MPI_HEADER_VERSION`.
- IOC state and fault definitions cover reset, ready, operational, fault, state masks, and PCI fault codes.
- System-interface register offsets include doorbell, write sequence, diagnostic, host interrupt status/mask, request queue, reply queue, and high-priority request queue.
- Message frame descriptor masks and context reply helpers define request/reply descriptor interpretation and context type packing.
- Function codes enumerate SCSI I/O, task management, IOC init/facts/config, port enable, events, firmware upload/download, target mode, FC/SAS/SATA, diagnostics, LAN, inband, and reset/handshake operations.
- SGE structures include simple 32/64-bit elements, chain 32/64-bit elements, transaction-context variants, and unions for SGL composition.
- SGE macros set/get flags, length, chain length, chain offset, direction, address size, context size, and element type.
- Standard message structures are `MSG_REQUEST_HEADER` and `MSG_DEFAULT_REPLY`.
- IOC status definitions cover common, config, SCSI, EEDP, target, FC, LAN, SAS, inband, diagnostic, and log-info flag/type values.

## Control Flow
This header has no executable control flow. It provides constants and packed protocol layouts consumed by Fusion source files that build and decode MPI messages. Runtime driver code uses these definitions to write message frames, interpret replies, program host-interface registers, and classify IOC errors.

## Dependencies
- Relies on MPI base integer types and pointer annotation macros such as `U8`, `U16`, `U32`, `U64`, and `MPI_POINTER`, which are supplied by companion LSI headers included by users of this file.
- Depends on C compiler support for flexible arrays in selected SGE structures.
- Intended for the Fusion MPT drivers built from `drivers/message/fusion`.

## Integration Points
- Included by Fusion base, transport, configuration, SCSI, LAN, control, and other MPI-specific headers/sources.
- Function codes and status values are the shared contract between Linux Fusion drivers and LSI firmware.
- SGE structures and macros are used when translating Linux scatter-gather I/O into MPI message frames.
- Request and reply header structures define common fields used across all MPI message types.

## Risks
- Protocol constants must remain firmware-compatible; changing numeric values or structure layout would break hardware communication.
- The header uses many aliases and historical obsolete values; cleanup risks breaking source compatibility with other Fusion headers.
- Some structures depend on externally defined type sizes, so include order and companion headers are important.
- SGE macros perform bitwise composition without type checking; callers must supply already-bounded lengths and valid flags.

## Test and Build Signals
- Compilation of Fusion drivers validates type availability and structure/macro use.
- Runtime signals include successful IOC initialization, request/reply queue operation, SGE DMA I/O, and correct IOC status decoding in selected Fusion transports.
- Compatibility tests should include SPI, FC, SAS, control, and LAN configurations because this header is shared across all of them.

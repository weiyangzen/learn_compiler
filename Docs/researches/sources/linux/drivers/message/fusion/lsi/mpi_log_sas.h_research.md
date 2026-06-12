# Research: sources/linux/drivers/message/fusion/lsi/mpi_log_sas.h

## Purpose

`mpi_log_sas.h` defines SAS `IOCLogInfo` originator, code, and sub-code constants for Fusion MPT firmware. It is used to decode SAS reply log information into IOP, port-layer, and integrated RAID error domains.

## Important APIs/Data Structures

- The header documents a 32-bit format: bits 31-28 are the MPI SAS log-info type, bits 27-24 are the originator, bits 23-16 are the log-info code, and bits 15-0 are code-specific detail.
- `SAS_LOGINFO_NEXUS_LOSS` and `SAS_LOGINFO_MASK` provide a specific high-level match for nexus-loss style errors.
- Originator constants include `IOC_LOGINFO_ORIGINATOR_IOP`, `IOC_LOGINFO_ORIGINATOR_PL`, and `IOC_LOGINFO_ORIGINATOR_IR`, with `IOC_LOGINFO_ORIGINATOR_MASK`.
- IOP codes cover invalid SAS addresses, invalid config pages, firmware upload failures, diagnostic message errors, task termination, enclosure-management issues, target-mode terminations, and timestamp events.
- Port-layer codes and sub-codes cover open failures, invalid SGLs, relative-offset/frame length problems, frame transfer errors, SATA/NCQ/link failures, discovery timeouts, reset/abort categories, transport/port-layer detail, and enclosure-management failures.
- IR codes cover RAID action errors, volume creation/activation failures, physical disk creation failures, compatibility failures, and device firmware update failures.
- Convenience prefixes `IOC_LOGINFO_PREFIX_IOP`, `IOC_LOGINFO_PREFIX_PL`, and `IOC_LOGINFO_PREFIX_IR` combine the SAS type with an originator.

## Control Flow

There is no direct control flow. Consumers mask and compare `IOCLogInfo` values from replies, usually first identifying the SAS type and originator, then decoding code and sub-code fields to choose diagnostics or recovery actions.

## Dependencies

The convenience prefix macros depend on `MPI_IOCLOGINFO_TYPE_SAS` and `MPI_IOCLOGINFO_TYPE_SHIFT`, which are not defined in this file and must come from the core MPI headers. The constants are otherwise preprocessor-only definitions.

## Integration Points

This file integrates with all SAS-capable reply paths that carry `IOCLogInfo`: SAS passthrough/control messages, IOC events, target-mode replies, RAID action replies, firmware upload/download, and config-page handling. It also overlaps semantically with `mpi_ioc.h` SAS event reason codes and `mpi_sas.h` SAS status values.

## Risks

- Prefix macros will not compile unless the core MPI log-info type macros are in scope first.
- Some names preserve historical misspellings such as `ERR0R`; external code may depend on these exact identifiers.
- Open-failure and discovery constants include overlapping numeric values for legacy and SAS-2 interpretations, so decoders must consider the full code/sub-code context.
- As protocol constants, any value change would break firmware log decoding and user diagnostics.

## Test/Build Signals

Compile users should resolve `MPI_IOCLOGINFO_TYPE_SAS` before including this header. Runtime validation is mostly diagnostic: known SAS `IOCLogInfo` values should decode to the correct originator and error family, while unknown low bits should be preserved in logs.

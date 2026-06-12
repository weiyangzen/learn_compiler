# Research: sources/linux/drivers/message/fusion/lsi/mpi_log_fc.h

## Purpose

`mpi_log_fc.h` defines Fibre Channel `IOCLogInfo` values returned in MPI default reply messages. It gives drivers and diagnostics symbolic names for firmware log codes spanning FC initiator, target, LAN, message-layer, link, context, invalid-field, and state-change subclasses.

## Important APIs/Data Structures

- `MpiIocLogInfoFc_t` is an enum of 32-bit log values.
- Values follow a documented `0xabcccccc` layout where the top nibble identifies Fibre Channel log info, the next nibble identifies the firmware subclass, and the low bits carry the subclass-specific code.
- Initiator codes cover frame ordering, bad start/end of frame, overruns, receiver errors, link failure, and transmit timeout.
- Target codes cover PDISC/login prerequisites, LIP-disrupted data/response paths, missing data, unsupported class, invalid login, and queue cleanup after logout.
- LAN codes identify transaction-context and SGL problems.
- Link codes identify loop initialization timeout, already-initialized loop, link-not-established, and CRC errors.
- Invalid-field and state-change bases reserve the lower 24 bits for additional detail.

## Control Flow

There is no executable control flow. Consumers compare the `IOCLogInfo` field from replies or event data against the enum values and branch into logging, retry, error recovery, or user-visible diagnostics.

## Dependencies

This header is standalone C enum content and assumes only normal C enum support. Semantically it depends on MPI reply structures that expose `IOCLogInfo`, such as replies in `mpi_ioc.h`, `mpi_lan.h`, `mpi_raid.h`, `mpi_sas.h`, `mpi_targ.h`, and `mpi_tool.h`.

## Integration Points

The enum integrates with IOC reply parsing and FC-specific error reporting. It complements generic `IOCStatus` handling by preserving firmware-specific detail that higher-level SCSI, FC, LAN, or target-mode code can translate into actionable messages.

## Risks

- These codes are ABI/debug contracts with firmware; renumbering or inserting values in the middle of a subclass would break stable decoding. The file explicitly says new values should be appended.
- Some entries are base/range markers rather than complete errors; consumers must preserve lower bits for invalid-field and state-change decoding.
- The header does not include a guard in the visible content, so duplicate inclusion behavior depends on the broader include pattern.

## Test/Build Signals

Compilation should expose `MpiIocLogInfoFc_t` wherever FC log decoding is needed. Runtime signals include accurate diagnostic strings or branch handling for `IOCLogInfo` values from FC initiator/target/link failures, with unknown values still logged numerically.

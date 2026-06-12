# Research: sources/linux/drivers/message/fusion/lsi/mpi_history.txt

## Purpose

This text file is the aggregate change history for the LSI Fusion-MPT MPI header set. It records the header set release version/date, current and prior versions for each header, and chronological per-file notes describing ABI additions, removals, renamed constants, page version bumps, and protocol support changes.

## Important APIs/Data Structures

- The release banner states `Header Set Release Version: 01.05.19` and `Header Set Release Date: 03-28-08`.
- The version table maps each header to current and prior versions, including `mpi_cnfg.h` current `01.05.18`, `mpi_init.h` current `01.05.09`, and `mpi_fc.h` current `01.05.01`.
- Per-file sections cover `mpi.h`, `mpi_ioc.h`, `mpi_cnfg.h`, `mpi_init.h`, `mpi_targ.h`, `mpi_fc.h`, `mpi_lan.h`, `mpi_raid.h`, `mpi_tool.h`, `mpi_inb.h`, `mpi_sas.h`, and `mpi_type.h`.
- The entries track important compatibility events such as `MPI_POINTER` adoption, new function codes, IOC status/event additions, config page additions, SAS expansion, SCSI IO32 removal/readdition, EEDP flag movement, and version-unit bumps.

## Control Flow

- The file has no executable control flow. Its logical flow starts with the release-level version table, then walks each MPI header independently in chronological order.
- Consumers use it as a provenance and compatibility guide: identify the current header version, compare against prior versions, then inspect the relevant file section for field, define, or semantic changes.
- The history helps explain why the headers contain obsolete aliases, renamed constants, restored structures, reserved fields, and page-version increments.

## Dependencies

- The history depends on the MPI header files it describes; it is meaningful only when kept in sync with those source headers.
- It cross-references the same protocol domains present in the header set: core MPI, IOC, config pages, initiator, target, Fibre Channel, LAN, RAID, tools, inband, SAS, and type definitions.
- It is not included by C code, but it is a documentation dependency for maintainers assessing ABI drift.

## Integration Points

- Maintainers use this file when updating or auditing the MPI header set against firmware releases.
- Driver and utility developers can use it to decide whether code needs guards for older firmware/header behavior, such as SCSI IO32 availability, SAS event definitions, or config page length/version changes.
- Research reports for individual headers can use this file to confirm release-level version numbers and the reason a field or define exists.

## Risks

- The file can become stale relative to individual headers. If the version table or per-file entries diverge from the actual header comments, compatibility decisions may be based on the wrong version.
- Some entries document removals followed by later reintroductions, such as SCSI IO32 and TargetAssistExtended. A reader who checks only one date can miss the final state.
- Date/version history is not a substitute for runtime capability checks. Firmware may not support every page, event, or function present in the headers.
- The history contains broad release notes, not precise C layout assertions; field offsets and exact masks still need to be taken from the corresponding header.

## Test/Build Signals

- Documentation signal: the release banner and per-header current versions should match the version comments in the headers being shipped.
- Review signal: when a header changes, this file should gain a corresponding entry and version table update.
- Compatibility signal: tests or audits should focus on entries that mention added/removed functions, changed page versions, renamed constants, and new bit definitions.
- Build signal: none directly, because the file is not compiled.

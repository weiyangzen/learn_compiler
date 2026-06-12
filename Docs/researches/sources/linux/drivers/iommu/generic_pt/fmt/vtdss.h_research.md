# Research: sources/linux/drivers/iommu/generic_pt/fmt/vtdss.h

## Purpose
This header implements the generic page-table format contract for Intel VT-d second-stage 3-, 4-, and 5-level page tables.

## Important APIs/Data Structures
Important descriptor bits include `VTDSS_FMT_R`, `VTDSS_FMT_W`, `VTDSS_FMT_A`, `VTDSS_FMT_D`, `VTDSS_FMT_SNP`, `VTDSS_FMT_OA`, and `VTDSS_FMT_PS`. The format supplies table/leaf address accessors, entry loading, leaf/table installation, attribute extraction, dirty-bit manipulation, software-bit mapping, protection conversion, initialization, and hardware-info export.

## Control Flow
Entry loading treats zero as empty, level 0 or page-size entries as leaves, and other present entries as tables. Leaf installation sets OA and descriptor bits and sets `PS` above level 0. Table installation uses read/write bits and atomic 64-bit install. Protection conversion requires at least read or write, optionally adds snoop, and rejects read-only mappings when forced-writable erratum handling is enabled.

## Dependencies
It depends on `defs_vtdss.h`, generic page-table definitions, Linux bitfield/log2 helpers, and IOMMU protection flags. Dirty tracking uses the VT-d D bit and 64-bit compare-exchange.

## Integration Points
`iommu_vtdss.c` instantiates this format. Intel IOMMU selects it for second-stage/nested translation support, and hardware info reports `ssptptr` plus address width encoding.

## Risks
The no-present-bit design means R/W bits define presence. Forced writable mode can reject otherwise valid read-only mappings due to a hardware erratum. Software bits use ignored descriptor fields and must avoid bits with hardware meaning.

## Test/Build Signals
KUnit configs cover top levels 2, 3, and 4. Dirty tracking and software-bit behavior are testable through generic IOMMU page-table KUnit and IOMMUFD dirty helpers when enabled.

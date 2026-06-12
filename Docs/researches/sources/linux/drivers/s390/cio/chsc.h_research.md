# Research: sources/linux/drivers/s390/cio/chsc.h

## Purpose
Declares the in-kernel CHSC data layouts and helper APIs used across the s390 common I/O stack. It centralizes request/response structures for subchannel, channel-path, measurement, QDIO, SCM, and PNSO operations.

## Important APIs/Data Structures
Measurement structures include `cmg_chars`, `cmg_cmcb`, `cmg_entry`, and `cmg_ext_entry`. Channel-path description structures include `channel_path_desc_fmt1` and `channel_path_desc_fmt3`. `struct css_chsc_char` represents CHSC facility bits. Request areas include `chsc_ssqd_area`, `chsc_scssc_area`, `chsc_scpd`, `chsc_sda_area`, and `chsc_scm_info`. The header declares helpers for SSD, SECM, channel-path vary/description, QDIO setup, SGIB, SIOSL, SCM, PNSO, and CSS ID lookup.

## Control Flow
No executable flow is defined beyond inline SCM stubs when `CONFIG_SCM_BUS` is disabled. The declared APIs are invoked by CSS initialization, channel-path registration/update, QDIO setup, device logging, and storage-class memory event processing.

## Dependencies
Includes s390 CSS characteristics, CHSC, CHPID, SCHID, and QDIO headers plus Linux device/types definitions. It depends on exact packed and page-aligned layout compatibility with firmware CHSC command blocks.

## Integration Points
`chsc.c` implements the declarations. `chp.c` stores the measurement and description data in `struct channel_path`. `css.c` uses `css_chsc_characteristics` and SECM helpers. `device.c` and other CIO users call SIOSL and channel-path helpers through this contract.

## Risks
The structures are hardware ABI layouts; field order, packing, alignment, and bitfield interpretation are high risk. Callers must allocate page-sized aligned areas for commands that require it and must gate optional commands by characteristic bits.

## Test/Build Signals
Compile-time signals are structure visibility and packed layout acceptance across s390 builds. Runtime signals include successful CHSC command responses for SSD, SSQD, SADC, SCPD, SCM, and PNSO paths, plus correct behavior when optional facilities are absent.

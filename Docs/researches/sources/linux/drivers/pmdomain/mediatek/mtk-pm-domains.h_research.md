# Research: sources/linux/drivers/pmdomain/mediatek/mtk-pm-domains.h

## Purpose
This header defines the shared data contract between MediaTek SoC-specific `mt*-pm-domains.h` tables and the generic `mtk-pm-domains.c` driver.

## Important APIs/Data Structures
Capability bits include active wakeup, SRAM wait/isolation, keep-default-off, domain supply, always-on, external buck isolation, infra-nao, strict bus protection, inverted SRAM PDN, modem power sequence, reset skipping, and secure infra power control. `struct scpsys_bus_prot_data` describes one bus-protection step. `enum scpsys_rtff_type` and `enum scpsys_mtcmos_type` select RTFF and direct/HWV handling. `struct scpsys_domain_data`, `struct scpsys_hwv_domain_data`, and `struct scpsys_soc_data` are the core data models.

## Control Flow
The header has no runtime code, but its macros construct the bus-protection arrays consumed by `scpsys_bus_protect_enable()` and `scpsys_bus_protect_disable()`. `MTK_SCPD_CAPS()` abstracts whether a runtime domain is backed by direct-control data or hardware-voter data.

## Dependencies
It depends on Linux bit macros being visible from includers and on the generic driver's interpretation of every field. It also embeds common SPM register offsets and power-status bits reused by multiple SoC headers.

## Integration Points
Every SoC table in this subset uses this header to express domain names, status bits, control offsets, SRAM fields, bus-protection steps, RTFF type, HWV registers, and controller type. It is the stable local ABI between data-only headers and executable driver logic.

## Risks
Changing structure fields or capability semantics affects all included SoCs. `SPM_MAX_BUS_PROT_DATA` limits each domain to seven protection entries; adding domains with longer sequences needs a contract change. The bus-protection macros encode controller names into enum constants, so naming mismatches fail at compile time.

## Test/Build Signals
The main signal is compile coverage of all SoC headers through `mtk-pm-domains.o`. Runtime signals are indirect: domains using each capability bit should exercise the intended sequencing without timeouts or genpd flag regressions.

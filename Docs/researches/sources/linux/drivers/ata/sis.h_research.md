# Research: sources/linux/drivers/ata/sis.h

## Purpose

`sis.h` is a tiny cross-driver header that exposes the `pata_sis.c` port-info descriptor needed by `sata_sis.c` when a SiS chipset port must be handled with PATA semantics instead of the SATA profile.

## Important APIs And Data Structures

- Forward declaration: `struct ata_port_info;`
- External symbol declaration: `extern const struct ata_port_info sis_info133_for_sata;`

## Control Flow

This header has no runtime control flow. Its role is compile-time linkage between the SATA and PATA SiS drivers.

## Dependencies

- Depends conceptually on libata's `struct ata_port_info`.
- Depends concretely on `pata_sis.c` providing `sis_info133_for_sata`.

## Integration Points

- Included by `sata_sis.c` so that mixed-mode SiS chipsets can assign a PATA-oriented port profile to one or both host ports.
- Serves as the narrow interface boundary between two otherwise separate low-level ATA drivers.

## Risks

- The contract is intentionally minimal. If the external symbol is renamed, removed, or its semantics change, `sata_sis.c` mixed-mode support breaks at build time or silently misconfigures ports.
- Because the header carries almost no context, maintainers need to understand the cross-file dependency when refactoring either driver.

## Test/Build Signals

- Build success for `sata_sis.c` in configurations that also include `pata_sis.c` is the main signal.
- Runtime relevance appears only on SiS chipsets that enter the mixed SATA/PATA modes handled in `sata_sis.c`.

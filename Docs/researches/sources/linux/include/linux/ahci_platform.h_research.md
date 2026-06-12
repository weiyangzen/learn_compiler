# Research: sources/linux/include/linux/ahci_platform.h

## Purpose
This header declares shared helpers for platform AHCI SATA controllers, including clocks, PHYs, resets, regulators, host initialization, shutdown, and suspend/resume.

## Important APIs/Data Structures
APIs enable/disable PHYs, clocks, resets, regulators, aggregate resources, retrieve resources, initialize a libata host, shut down, and perform host/platform PM. Flags request reset acquisition and reset triggering.

## Control Flow
Platform drivers obtain resources with `ahci_platform_get_resources()`, enable them in dependency order, initialize the AHCI host, and use suspend/resume/shutdown helpers to quiesce or restore hardware.

## Dependencies
It depends on AHCI private state, platform devices, clocks, reset/regulator/PHY implementations, libata port info, and SCSI host templates.

## Integration Points
SoC AHCI platform drivers use this common layer instead of duplicating resource sequencing.

## Risks
Resource enable/disable ordering is critical. Error paths must unwind partial enables. Reset flags alter hardware behavior and can break controllers if misapplied.

## Test/Build Signals
Signals include platform AHCI build coverage, probe/defer behavior, SATA device detection, shutdown, and suspend/resume tests.

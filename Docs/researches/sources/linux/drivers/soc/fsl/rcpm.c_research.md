# Research: sources/linux/drivers/soc/fsl/rcpm.c

## Purpose
This file implements the Freescale/NXP QorIQ RCPM platform driver. Its suspend prepare hook collects wakeup-source bit settings from devices and ORs them into IPPDEXPCR wakeup registers so selected devices can wake the system.

## Important APIs and Data Structures
`struct rcpm` stores the number of wakeup cells, mapped IPPDEXPCR base, and endianness. `rcpm_pm_prepare` is the central PM callback. `copy_ippdexpcr1_setting` handles the LS1021A erratum by mirroring IPPDEXPCR1 into SCFG_SPARECR8.

## Control Flow
`rcpm_probe` maps the register resource, reads the optional `little-endian` property and required `#fsl,rcpm-wakeup-cells`, and stores driver data. During suspend prepare, the driver scans all wakeup sources, reads each parent device's `fsl,rcpm-wakeup` array, filters by matching DT phandle when in OF mode, ORs per-cell settings, writes nonzero settings to IPPDEXPCR registers with the configured endianness, and applies the LS1021A workaround for cell 1.

## Dependencies
The driver uses platform, OF, ACPI match support, wakeup source iteration, suspend PM ops, and MMIO accessors. It recognizes OF compatible `fsl,qoriq-rcpm-2.1+` and ACPI id `NXP0015`.

## Integration Points
Wake-capable child or peer devices provide `fsl,rcpm-wakeup` properties referencing the RCPM node and register bit values. The PM core calls the prepare callback before suspend. LS1021A systems also depend on an `fsl,ls1021a-scfg` syscon node for the erratum mirror.

## Risks
The code ORs bits only and does not clear wake settings, so stale hardware state must be acceptable or handled elsewhere. `RCPM_WAKEUP_CELL_MAX_SIZE` bounds the local arrays and must cover DT data. ACPI mode assumes one RCPM controller. Wakeup source iteration depends on parent devices carrying the property.

## Test and Build Signals
Build with OF and ACPI configurations. Runtime signals include successful probe, correct suspend prepare writes for devices with active wakeup sources, no array overrun for configured wakeup cell counts, and LS1021A mirror writes when applicable.

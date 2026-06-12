# Research: sources/linux/drivers/thermal/intel/intel_pch_thermal.c

## Purpose
This PCI driver exposes Intel PCH thermal sensor readings as thermal zones and manages PCH thermal sensor enablement across suspend/resume. It supports multiple PCH board families using the same Wildcat Point-style register layout.

## Important APIs/Data Structures
`struct pch_thermal_device` stores the mapped MMIO base, PCI device, thermal zone, and whether BIOS had already enabled the sensor. Register macros define temperature, enable/lock, catastrophic trip, hot level, and power-management threshold fields. Module parameters `delay_timeout` and `delay_cnt` control suspend cooling delay behavior.

## Control Flow
Probe enables PCI, requests BARs, maps BAR0, enables the thermal sensor unless BIOS already did or the register is locked, reads critical/hot trips from MMIO, optionally adds an ACPI passive trip, registers and enables a thermal zone named by board type. Suspend-noirq disables the sensor if the driver enabled it; otherwise, for s2idle, it polls PCH temperature against a threshold and sleeps to help S0ix entry. Resume re-enables the sensor if needed.

## Dependencies
The driver depends on PCI MMIO, the thermal core, optional ACPI passive trip support, and suspend state helpers.

## Integration Points
It binds through a PCI device ID table for HSW, WPT, SKL, CNL, CML, LWB, and WBG PCH thermal devices. ACPI companion data can add a passive trip through `_PSV`.

## Risks
If BIOS locks TSEL while disabled, probe fails. The suspend cooling loop can add significant delay, bounded by module parameters. Temperature conversion uses fixed half-degree encoding and -50C offset.

## Test/Build Signals
Runtime signals include thermal zones named `pch_*`, valid temperature reads from BAR0, trip registration from CTT/PHL and optional `_PSV`, and suspend messages showing PCH cooling decisions on s2idle.

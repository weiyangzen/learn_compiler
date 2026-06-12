# Research: sources/linux/drivers/thermal/intel/int340x_thermal/processor_thermal_device_pci.c

## Purpose
This is the processor thermal PCI driver for newer Intel processors. It adds MMIO package-temperature threshold handling, optional MSI/MSI-X interrupt routing, an MMIO-backed thermal zone, and feature-flag-driven processor thermal submodules.

## Important APIs/Data Structures
`struct proc_thermal_pci` stores the PCI device, shared `proc_thermal_device`, MMIO thermal zone, delayed work, stored threshold, and whether legacy ACPI setup failed. `proc_thermal_mmio_info[]` maps logical register fields to offsets, shifts, and masks. MSI IDs include package thermal, DDR thermal, power floor, and workload change. The thermal zone `TCPU_PCI` exposes one writable passive trip.

## Control Flow
Probe enables the PCI device, initializes delayed work, calls `proc_thermal_mmio_add()` with feature flags, optionally calls `proc_thermal_add()`, registers `TCPU_PCI`, chooses MSI or legacy IRQ, requests threaded IRQs, and enables the zone. The hard IRQ handler checks workload-hint and power-floor sources, schedules threaded callbacks, handles package threshold status by disabling threshold interrupts and scheduling delayed work, then acknowledges PCI status. The work function updates the thermal zone and re-enables the threshold interrupt.

## Dependencies
The driver depends on PCI BAR MMIO via shared processor thermal code, thermal core, interrupt APIs, and optional modules for RAPL, RFIM, workload hints, power floor, PTC, and SoC slider.

## Integration Points
PCI ID table feature masks select submodule activation for ADL, LNLM, MTLP, ARL, RPL, PTL, WCL, and NVL devices. It also hooks into the common processor thermal ACPI zone when available.

## Risks
MSI mapping uses static global state, so multiple devices would need careful review. Resume writes `stored_thres / 1000` directly to the threshold register, while normal set-trip stores a TjMax-relative value. Legacy ACPI failure is tolerated, so some systems run with MMIO zone only.

## Test/Build Signals
Runtime signals include a `TCPU_PCI` thermal zone, interrupts updating the zone after the configured delay, optional sysfs groups from feature modules, and successful suspend/resume threshold restoration.

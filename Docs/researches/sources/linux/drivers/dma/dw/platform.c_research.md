# Research: sources/linux/drivers/dma/dw/platform.c

## Purpose
- Implements the platform-device transport wrapper for DesignWare DMAC controllers.
- Handles MMIO resource mapping, clock and runtime-PM setup, optional DT/platform-data parsing, OF/ACPI controller registration, and shutdown/suspend sequencing.

## Important APIs/Data Structures
- `dw_probe()` builds a `dw_dma_chip` from platform resources and delegates controller initialization to the selected backend descriptor from firmware match data.
- `dw_remove()` unwinds ACPI and OF controller registration, delegates removal to the backend, and tears down runtime PM and clocks.
- `dw_shutdown()` forcibly disables active DMA during system shutdown while defensively powering the device for platforms that may already be runtime-suspended.
- `dw_suspend_late()` and `dw_resume_early()` implement system-sleep clock and DMA enable sequencing.

## Control Flow
- Probe obtains the backend match data, clones it, allocates the chip, fetches IRQ and MMIO resources, enforces a 32-bit DMA mask, resolves platform data from static data or DT parsing, then enables clocks and runtime PM before calling the backend probe.
- After successful core probe, it stores driver data and registers both OF and ACPI DMA controller mappings if applicable.
- Remove frees firmware-controller registrations first, then delegates backend teardown, disables runtime PM, and turns off the clock.
- Shutdown and system-sleep paths explicitly disable the DMA engine through the shared helper layer while coordinating runtime PM and clock state.

## Dependencies
- Depends on platform device APIs, clocks, runtime PM, OF and ACPI match/registration helpers, DMA mapping APIs, and the shared DW DMAC core/backends.
- Uses the backend policy descriptors from `internal.h` selected by OF or ACPI match tables.

## Integration Points
- This is the main wrapper for DT- or ACPI-described embedded DW DMAC blocks.
- It bridges firmware discovery to the common core and the OF/ACPI translation helpers so downstream DMA clients can request channels.
- Clock and PM handling here directly condition whether the shared core can safely access registers.

## Risks
- Probe mixes several optional data sources: match data, platform data, and DT parsing. Misordered assumptions here could produce half-initialized chips.
- Shutdown must force-disable DMA even when runtime PM may have powered the device off already, so the unconditional PM get/put pattern is intentionally conservative and easy to regress.
- Clock handling spans probe, remove, shutdown, and system sleep; imbalance here can break either power management or register access.

## Test/Build Signals
- Build success under platform, OF, and ACPI configurations is the first signal.
- Runtime validation includes successful probe through both OF and ACPI match tables, client channel translation, and clean suspend/resume/shutdown behavior.

# Research: sources/linux/drivers/media/pci/cobalt/cobalt-cpld.c

## Purpose
Provides Cobalt CPLD access, status reporting, and HSMA output clock programming through the onboard SI570/SI598-style oscillator registers.

## Important APIs/Data Structures
Exports `cobalt_cpld_status` and `cobalt_cpld_set_freq`. Internal accessors `cpld_read` and `cpld_write` use the Cobalt CPU bus helpers against `COBALT_BUS_CPLD_BASE`. The `multipliers` table enumerates valid `hsdiv * n1` oscillator divisors.

## Control Flow
`cobalt_cpld_status` reads the CPLD revision and dispatches supported revisions 3-5 to `cpld_info_ver3`, which logs control, oscillator, serial, temperature, and voltage registers. `cobalt_cpld_set_freq` searches the multiplier table for a DCO frequency within range, computes RFREQ/register values, writes the SI570 registers, triggers load/reset sequences, reads the registers back, and retries up to three times.

## Dependencies
Depends on `cobalt-driver.h` for CPU bus access and logging, Linux delay APIs, and fixed hardware register offsets. It relies on 64-bit arithmetic helpers available in the kernel.

## Integration Points
`cobalt-v4l2.c` calls `cobalt_cpld_set_freq` when enabling HDMI output so the output pixel clock matches DV timings. `cobalt_log_status` calls `cobalt_cpld_status` for diagnostics.

## Risks
Clock programming is hardware-sensitive and contains a deliberately unusual reset/load sequence. Incorrect frequency calculations or unsupported output clocks cause output enable failure. The status code assumes register layout compatibility for revisions 3-5.

## Test/Build Signals
Build requires 64-bit division helpers and Cobalt bus helpers. Runtime signals include successful output at requested pixel clocks, log messages showing retry counts, and stable CPLD status output under `VIDIOC_LOG_STATUS`.

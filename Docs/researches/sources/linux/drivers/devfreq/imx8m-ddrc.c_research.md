# Research: sources/linux/drivers/devfreq/imx8m-ddrc.c

## Purpose
`imx8m-ddrc.c` is an i.MX8M DDR controller devfreq driver. It delegates the actual DDR DVFS switch to firmware via secure monitor calls, but it validates the firmware frequency table, synchronizes clock-parent state in Linux, and exposes the controller as a userspace-driven devfreq device.

## Important APIs/data structures
- `struct imx8m_ddrc_freq`: firmware-supplied frequency entry containing MT/s rate, SMC index, and required parent-clock indices.
- `struct imx8m_ddrc`: driver state with devfreq profile, devfreq handle, four relevant clocks, and a small fixed-size firmware frequency table.
- Key helpers:
  - `imx8m_ddrc_init_freq_info()`
  - `imx8m_ddrc_check_opps()`
  - `imx8m_ddrc_set_freq()`
  - `imx8m_ddrc_target()`

## Control flow
- Probe asks firmware for the number of supported DDR frequencies and their metadata through `IMX_SIP_DDR_DVFS` SMC calls.
- It fetches the `core`, `pll`, `alt`, and `apb` clocks, loads the OPP table from DT, and disables any DT OPPs not supported by firmware.
- The devfreq profile uses the `userspace` governor and reports/sets the current rate via `dram_core`.
- `imx8m_ddrc_target()` resolves the requested OPP, skips if already at that rate, finds the corresponding firmware entry, and calls `imx8m_ddrc_set_freq()`.
- `imx8m_ddrc_set_freq()`:
  - resolves the new clock parents from stored parent indices
  - temporarily prepares/enables those parents
  - issues the SMC request
  - updates Linux clock-parent relationships to reflect firmware’s new muxing
  - refreshes PLL rate state and drops temporary references

## Dependencies
- Devfreq core, PM OPP, common clock framework, ARM SMCCC, DT OPP descriptions, and firmware support for the `IMX_SIP_DDR_DVFS` ABI.

## Integration points
- Firmware is the authoritative source of supported DDR frequencies and parent topology.
- The OPP table in DT acts as a policy/input list but is filtered against firmware capabilities.
- Exposes the device to userspace devfreq control rather than autonomous scaling.

## Risks
- The driver assumes a 1:1 conceptual mapping between firmware frequencies and DT OPPs; mismatches are handled by disabling OPPs, but severe firmware/DT drift can still make the device unusable.
- Successful frequency switching depends on keeping Linux clock-parent state synchronized with opaque firmware actions.
- Frequency matching uses rounded MT/s comparisons with tolerance, which is practical but imprecise.

## Test/build signals
- Successful probe requires working DDR DVFS firmware support; failure to query the frequency table aborts probing early.
- Runtime signals include disabled unsupported OPPs in logs, correct `dram_core` rate readback after switches, and a registered devfreq device using the `userspace` governor.

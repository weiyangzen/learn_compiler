# Research: sources/linux/arch/mips/lantiq/xway/clk.c

## Purpose
- Computes CPU, FPI, and PPE clock frequencies for multiple XWAY-family SoCs directly from CGU register fields.

## Important APIs/Data Structures
- Exports per-SoC helpers such as `ltq_danube_cpu_hz()`, `ltq_danube_fpi_hz()`, `ltq_danube_pp32_hz()`, `ltq_ar9_cpu_hz()`, `ltq_vr9_cpu_hz()`, `ltq_ar10_fpi_hz()`, and `ltq_grx390_pp32_hz()`.
- Uses the local `ram_clocks[]` table and CGU register macros like `CGU_SYS`, `CGU_SYS_XRX`, and `CGU_IF_CLK_AR10` to decode hardware dividers and selectors.

## Control Flow
- Each helper reads one or more CGU registers, decodes SoC-specific mux or divider fields, and returns a fixed frequency constant or a divider-derived variant.
- Legacy SoCs such as Danube and AR9 derive FPI/CPU rates mostly from DDR/system-clock bits, while VR9/AR10/GRX390 decode wider selector fields and distinct interface-clock registers.

## Dependencies
- Depends on `ltq_cgu_r32()` MMIO accessors and rate constants from `../clk.h`.
- These helpers are not standalone drivers; they are called by `xway/sysctrl.c` when populating static clocks.

## Integration Points
- Provides the frequency source of truth used by the generic Lantiq clock layer and by timer initialization through the static clock registration path.
- Any device driver consuming CPU/FPI/PPE clocks indirectly depends on these calculations.

## Risks
- Incorrect divider decoding skews the entire platform timing model, including serial baud, timers, bus timings, and software delay calibration.
- The logic assumes exact register semantics for each supported SoC family; reusing a helper on the wrong compatible string would be unsafe.

## Test/Build Signals
- These helpers do not log by themselves; validation appears later when the common clock layer reports CPU speed and peripherals behave at correct rates.
- Successful boot across each supported SoC family is the practical coverage signal.

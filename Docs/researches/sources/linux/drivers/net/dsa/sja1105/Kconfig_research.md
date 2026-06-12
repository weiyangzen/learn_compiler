# Research: sources/linux/drivers/net/dsa/sja1105/Kconfig

## Purpose
This Kconfig file exposes build-time options for the NXP SJA1105/SJA1110 DSA switch driver and optional feature blocks for PTP, Time-Aware Scheduler, and Virtual Links.

## Important APIs/Data Structures
The key symbols are `NET_DSA_SJA1105`, `NET_DSA_SJA1105_PTP`, `NET_DSA_SJA1105_TAS`, and `NET_DSA_SJA1105_VL`. The base driver is tristate and selects required helper subsystems: SJA1105 DSA tagging, XPCS, packing helpers, and CRC32. Optional symbols are booleans layered on top of the base driver and relevant networking features.

## Control Flow
Kconfig evaluation first controls whether the base SJA1105 module can be built, requiring DSA, SPI, and optional PTP clock support. If enabled, users may enable PTP only with `PTP_1588_CLOCK`; TAS only with the base driver, taprio scheduling, and PTP; and VL only when TAS is enabled. These symbols later drive object inclusion in the Makefile and preprocessor availability in the driver.

## Dependencies
The base symbol depends on `NET_DSA`, `SPI`, and `PTP_1588_CLOCK_OPTIONAL`. PTP depends on `PTP_1588_CLOCK`. TAS depends on `NET_SCH_TAPRIO`, the built-in/module compatibility expression `NET_SCH_TAPRIO=y || NET_DSA_SJA1105=m`, and PTP support. VL depends on TAS.

## Integration Points
The selected tag protocol must match DSA tagger support used by the SJA1105 driver. `PCS_XPCS`, `PACKING`, and `CRC32` are selected because other SJA1105 source files use those library facilities. The optional symbols gate extra objects in `Makefile`, controlling whether PTP, TAS, and virtual-link code participates in the driver.

## Risks
The feature dependency chain is strict: TAS requires PTP, and VL requires TAS, so configuration mistakes can remove expected offloads. The taprio built-in/module condition avoids invalid linkage but may surprise users building mixed-in support. Selecting helper libraries from the base driver increases build footprint whenever the SJA1105 driver is enabled.

## Test/Build Signals
Build signals include successful configuration of `NET_DSA_SJA1105` as built-in and module, plus feature combinations for PTP, TAS, and VL. Menuconfig should show the expected help text and enforce dependency visibility. The resulting build should include only the objects allowed by the selected symbols.

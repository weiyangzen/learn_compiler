# Research: sources/linux/drivers/misc/atmel-ssc.c

## Purpose
Implements the shared platform driver and allocation API for Atmel AT91 Synchronous Serial Controller blocks.

## Important APIs/Data Structures
Global `ssc_list` tracks probed controllers and `user_lock` serializes list/user-count access. Exported APIs are `ssc_request(unsigned int ssc_num)` and `ssc_free(struct ssc_device *ssc)`. Platform data variants describe DMA and FSLEN extension capability. OF and platform id tables match AT91 SSC variants.

## Control Flow
Probe allocates `struct ssc_device`, resolves variant data from OF or platform id, reads optional `atmel,clk-from-rk-pin`, maps registers, gets `pclk`, disables all SSC interrupts, records IRQ, adds the device to `ssc_list`, and optionally auto-registers audio DAI use. `ssc_request()` looks up by OF alias or platform id, rejects missing or busy devices, increments `user`, and prepares the clock. `ssc_free()` decrements `user` and unprepares the clock. Remove unregisters optional audio DAI state and removes the device from the list.

## Dependencies
Depends on platform device, OF matching, clocks, I/O mapping, `linux/atmel-ssc.h`, and optionally Atmel ASoC SSC DAI helpers when `CONFIG_SND_ATMEL_SOC_SSC` is enabled.

## Integration Points
Other kernel drivers request SSC instances via exported symbols. Device tree aliases named `ssc` determine numeric lookup for OF devices. Audio integration occurs when `#sound-dai-cells` is present and the ASoC SSC support is enabled.

## Risks
Only one user is allowed per SSC instance. Clock prepare/unprepare is tied to request/free rather than probe lifetime. The non-audio fallback returns `-ENOTSUPP` if a sound DAI property exists without audio support, but probe only logs the failure.

## Test/Build Signals
Build should cover OF and non-OF matching plus audio-enabled/disabled configs. Runtime tests should verify alias lookup, busy rejection, interrupt disable at probe, clock prepare/unprepare pairing, and audio DAI setup/release behavior.

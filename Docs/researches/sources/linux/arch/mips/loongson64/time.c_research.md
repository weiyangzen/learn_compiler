# Research: sources/linux/arch/mips/loongson64/time.c

## Purpose
- Initializes Loongson64 timer frequency and optionally hands timer delivery over to the RS780 HPET driver.

## Important APIs/Data Structures
- `plat_time_init()` optionally reads CPU clock frequency from the CPU node clock provider when booting from DTB, sets `mips_hpt_frequency`, and conditionally calls `setup_hpet_timer()`.
- Uses OF clock APIs to resolve the CPU clock on DT-based boots instead of trusting firmware globals alone.

## Control Flow
- DTB boots initialize the OF clock framework, fetch CPU0 clock rate, update `cpu_clock_freq`, and then all boots program the standard CP0 counter frequency before optionally enabling HPET.

## Dependencies
- Depends on `loongson_sysconf.fw_interface`, OF clock bindings, and the optional HPET file controlled by Kconfig.

## Integration Points
- Complements `env.c`, which supplies `cpu_clock_freq` for LEFI boots, and extends timer setup when external HPET support is compiled in.

## Risks
- Clock-provider lookup failure leaves the kernel without an updated CPU frequency on DT boots; HPET enablement adds another failure mode when configured.

## Test/Build Signals
- Boot logs should not report CPU-node clock lookup errors, and timer interrupts should remain stable in both DT and LEFI configurations.

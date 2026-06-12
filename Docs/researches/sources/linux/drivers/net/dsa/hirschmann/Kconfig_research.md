# Research: sources/linux/drivers/net/dsa/hirschmann/Kconfig

## Purpose
This Kconfig fragment defines the build-time option for the Hirschmann Hellcreek TSN DSA switch driver. It exposes `NET_DSA_HIRSCHMANN_HELLCREEK` as a tristate option and documents the minimum kernel features required to build the driver.

## Important APIs and data structures
- `config NET_DSA_HIRSCHMANN_HELLCREEK` is the only symbol in the file.
- The option is presented as `Hirschmann Hellcreek TSN Switch support`.
- Dependencies are `HAS_IOMEM`, `NET_DSA`, `PTP_1588_CLOCK`, `LEDS_CLASS`, and `NET_SCH_TAPRIO`.
- It selects `NET_DSA_TAG_HELLCREEK`.

## Control flow
Kconfig has no runtime control flow. During configuration, this symbol controls whether the Hellcreek objects listed in the local Makefile are not built, built-in, or built as a module. The dependencies enforce availability of MMIO access, DSA, PTP clock support, LED class devices, and taprio offload interfaces before the driver can be selected.

## Dependencies
The dependencies align with source usage: `hellcreek.c` maps MMIO and registers a DSA switch, `hellcreek_ptp.c` registers a PHC and LEDs, `hellcreek_hwtstamp.c` exposes timestamping, and taprio/Qbv scheduling hooks require `NET_SCH_TAPRIO`.

## Integration points
- The selected DSA tag driver must match `DSA_TAG_PROTO_HELLCREEK` returned by the Hellcreek switch ops.
- This symbol drives `obj-$(CONFIG_NET_DSA_HIRSCHMANN_HELLCREEK)` in the local Makefile.
- Platform device probing depends on OF match data in `hellcreek.c`, so enabling this symbol is necessary but not sufficient for runtime binding.

## Risks
- `select NET_DSA_TAG_HELLCREEK` assumes the tag driver has no unmet dependencies that should instead be expressed as `depends on`.
- The driver hard-depends on LED and PTP support because PTP setup requires LED DT nodes; configurations without those subsystems cannot build this driver.
- Missing broader compile-test guards can limit build coverage on architectures without realistic Hellcreek hardware.

## Test/build signals
Configuration tests should verify `NET_DSA_HIRSCHMANN_HELLCREEK=m` and `=y` select/build `hellcreek_sw` and the Hellcreek tag protocol. Build failures in the related C files will surface only when all listed dependencies are enabled.

# Research: sources/linux/arch/mips/lantiq/falcon/sysctrl.c

## Purpose
- Brings up Falcon system-control register blocks, derives static clock rates, enables the GPE/ONU core, and registers per-device clkdev entries that control activation, gating, and reboot semantics.

## Important APIs/Data Structures
- Global mappings `ltq_sys1_membase` and `ltq_ebu_membase` expose Falcon sys1 and EBU regions to the rest of the platform.
- Clock operation helpers are `sysctl_activate()`, `sysctl_deactivate()`, `sysctl_clken()`, `sysctl_clkdis()`, and `sysctl_reboot()`.
- `clkdev_add_sys()` allocates `struct clk` instances for individual devices, and `ltq_soc_init()` is the platform entry point.

## Control Flow
- `ltq_soc_init()` locates required DT nodes, requests and ioremaps the status, EBU, and three sysctrl regions, then stores their base pointers for later use.
- It calls `falcon_gpe_enable()` to derive the ONU/GPE clock from fuse status, apply the frequency, and enable it through `SYS1_INFRAC` sequencing.
- CPU/FPI/IO static clock rates are then derived from `SYS1_CPU0CC`, after which the function registers a set of clock domains for GPIO, pad, serial, SPI, and I2C devices using sysctrl-backed callbacks.

## Dependencies
- Depends on device tree compatible nodes such as `lantiq,status-falcon`, `lantiq,ebu-falcon`, `lantiq,sys1-falcon`, `lantiq,syseth-falcon`, and `lantiq,sysgpe-falcon`.
- Uses the shared `struct clk` definition from `../clk.h` and the common Lantiq SoC interface from `../prom.h`.

## Integration Points
- This function is called by the generic Lantiq clock layer before timer initialization completes, so it is a central early-boot dependency.
- The clkdev registrations let later drivers retrieve clocks by device-name strings and exercise activation/gating through the local callbacks.

## Risks
- The file manipulates foundational clock and reset registers; a wrong bit mask can lock out buses or peripherals long before driver probe provides better diagnostics.
- DT node absence is fatal because the code intentionally `panic()`s when core resources are missing.

## Test/Build Signals
- Boot success requires all DT resources to resolve and ioremap cleanly.
- Clock consumers for GPIO, serial, SPI, and I2C provide indirect runtime validation because they depend on these registered clkdev mappings.

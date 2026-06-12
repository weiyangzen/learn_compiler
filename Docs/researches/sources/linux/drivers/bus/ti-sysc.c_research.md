# Research: sources/linux/drivers/bus/ti-sysc.c

## Purpose
This driver manages TI interconnect target wrapper blocks (`ti,sysc-*`) that sit in front of many OMAP/AM/DRA peripheral IPs. It discovers wrapper register layout from DT, applies SoC- and revision-specific quirks, manages clocks/resets/runtime PM, and then populates child platform devices beneath the wrapper.

## Important APIs/Data Structures
- `struct sysc`: per-wrapper state including mapped register window, offsets, clocks, reset control, revision/sysconfig snapshots, PM flags, and quirk callbacks.
- `struct sysc_soc_info`: process-wide shared SoC state for detected SoC type, disabled-module lists, and CPU PM restore notifications.
- Capability tables such as `sysc_omap2`, `sysc_omap4`, `sysc_pruss`, plus `struct sysc_regbits`: define register bit positions and wrapper behavior by compatible string.
- Core helpers: `sysc_get_clocks()`, `sysc_init_module()`, `sysc_reset()`, `sysc_runtime_suspend()`, `sysc_runtime_resume()`, `sysc_child_add_clocks()`.
- Probe/remove entry points: `sysc_probe()` and `sysc_remove()`.

## Control Flow
- Module load registers a platform-bus notifier and the `ti-sysc` platform driver in `sysc_init()`.
- `sysc_probe()` allocates `struct sysc`, initializes shared SoC metadata once, selects capability data from the OF match, parses DT quirks and wrapper register offsets, and rejects modules disabled for the current SoC or reserved active timers.
- Probe then acquires clocks/resets, initializes the wrapper enough to read revision data, applies early and revision-based quirks, enables runtime PM, and balances boot-time clock state against PM usage counts.
- If the module is not marked reserved, `of_platform_populate()` instantiates child devices; the platform-bus notifier wires the parent clocks into those children through `clkdev_create()`.
- Runtime PM suspend/resume flows go through `sysc_runtime_suspend()` and `sysc_runtime_resume()`, which gate clocks, assert/deassert reset, and program wrapper `SYSCONFIG` idle/autoidle state unless the module is in legacy mode.
- System suspend noirq callbacks may fully reinitialize state on resume via `sysc_reinit_module()` for wrappers tagged with context-loss quirks.

## Dependencies
- Linux clock, reset, runtime PM, CPU PM notifier, OF address/range parsing, and platform-device infrastructure.
- TI-specific platform data from `<linux/platform_data/ti-sysc.h>` for legacy init/idle/clockdomain callbacks.
- DT bindings from `<dt-bindings/bus/ti-sysc.h>`.
- Child device creation relies on `of_platform_populate()` and platform bus notifications.

## Integration Points
- Device tree is the main contract: compatible string selects capability tables, `ranges` define wrapper address space, and properties like `ti,sysc-mask`, `ti,syss-mask`, `ti,sysc-sidle`, `ti,sysc-midle`, `ti,hwmods`, and quirk booleans steer behavior.
- Legacy OMAP platform code can still supply callbacks for clockdomains and module init/idle/enable.
- Child drivers depend on this wrapper to expose clocks and to keep wrapper PM state coherent around child runtime suspend/resume.
- CPU cluster PM exit can trigger wrapper restore for modules added through `sysc_add_restored()`.

## Risks
- The file is quirk-heavy and highly stateful; wrong revision matching or wrong register offsets can turn PM/reset sequences into hard hangs or interconnect faults.
- Clock and reset ordering is delicate, especially for modules with `OPT_CLKS_IN_RESET`, watchdog/I2C/RTC/DSS quirks, and partially initialized bootloader state.
- Shared global SoC bookkeeping means bugs can affect multiple wrapper instances, not just one device.
- Reserved timer handling and old-DTB compatibility paths imply behavior can depend on board firmware history, not just current source.

## Test/Build Signals
- Build signal: successful registration through `module_init(sysc_init)` and OF matching against `sysc_match`.
- Boot/runtime signal: debug prints from `sysc_show_registers()`, successful child population under wrapper nodes, and functioning runtime PM on child devices.
- Suspend/resume signal: wrappers with `SYSC_QUIRK_REINIT_ON_CTX_LOST` should survive CPU cluster idle and system suspend without losing child functionality.
- Failure signals include `OCP softreset timed out`, child clock-add errors, probe rejection for disabled/reserved devices, and warnings about incomplete DTBs or lost context.

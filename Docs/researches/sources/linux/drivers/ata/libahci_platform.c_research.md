# Research: sources/linux/drivers/ata/libahci_platform.c

## Purpose
`libahci_platform.c` adapts the generic AHCI core to non-PCI platform devices. It is responsible for acquiring firmware-described resources such as MMIO ranges, clocks, resets, PHYs, regulators, and runtime PM; sequencing those resources on and off; creating an AHCI/libata host from a platform device; and handling shutdown and suspend/resume around the shared `libahci` engine.

## Important APIs and Data Structures
- `ahci_platform_ops`: `ahci_ops` plus a platform-specific `host_stop` hook that disables external resources.
- Resource sequencing helpers:
  - `ahci_platform_enable_phys()` / `ahci_platform_disable_phys()`
  - `ahci_platform_enable_clks()` / `ahci_platform_disable_clks()`
  - `ahci_platform_enable_regulators()` / `ahci_platform_disable_regulators()`
  - `ahci_platform_deassert_rsts()` / `ahci_platform_assert_rsts()`
  - `ahci_platform_enable_resources()` / `ahci_platform_disable_resources()`
- Discovery/allocation helpers:
  - `ahci_platform_get_resources()`
  - `ahci_platform_get_firmware()`
  - `ahci_platform_find_max_port_id()`
  - `ahci_platform_find_clk()`
- Host lifecycle helpers:
  - `ahci_platform_init_host()`
  - `ahci_platform_shutdown()`
  - `ahci_platform_suspend_host()` / `ahci_platform_resume_host()`
  - `ahci_platform_suspend()` / `ahci_platform_resume()`

## Control Flow
Resource acquisition begins in `ahci_platform_get_resources()`. The function opens a devres group, determines the maximum firmware port index so it can size `struct ahci_host_priv` and its flexible `phys[]` array, maps the AHCI MMIO resource, gathers clocks either through `devm_clk_bulk_get_all()` or a single optional fallback clock, retrieves shared controller and PHY regulators, optionally gets a reset-control array, and allocates per-port target-power regulator storage.

Firmware child nodes then drive per-port setup. For each enabled child node, the code reads the `reg` port index, validates bounds, records the enabled-port bitmap, optionally instantiates a child platform device so a target regulator can be requested from that child, and calls `ahci_platform_get_phy()` to retrieve an OF PHY handle. If there are no child nodes, a compatibility fallback treats port 0 as the only relevant port. `ahci_platform_get_firmware()` then imports optional firmware overrides for host capabilities, implemented-port map, and per-port command capability bits.

Once resources are described, runtime PM is enabled and synchronized, and the populated `ahci_host_priv` is returned. Actual power-up is done separately by `ahci_platform_enable_resources()`, which enables regulators, then clocks, then deasserts resets, then powers on PHYs. Any failure unwinds in exact reverse order.

`ahci_platform_init_host()` bridges these platform resources into libahci/libata. It fetches the primary IRQ, stores it in `hpriv`, seeds an `ata_port_info` template with host flags, runs `ahci_save_initial_config()`, propagates capability bits like NCQ and PMP into the port template, enables enclosure-management support if present, allocates the ATA host sized to the larger of `CAP.NP` or the implemented-port bitmap, marks dummy ports for unimplemented slots, optionally enables a 64-bit DMA mask, resets the controller, initializes ports/interrupt state, prints controller info, and finally activates the host with `ahci_host_activate()`.

System lifecycle paths are thin wrappers around the same shared pieces. `ahci_platform_shutdown()` freezes each port, stops its DMA engine, and then disables and clears host interrupts to avoid kexec interference. `ahci_platform_suspend_host()` disables AHCI interrupts before `ata_host_suspend()`, optionally powers off PHYs, and refuses suspend entirely when `AHCI_HFLAG_NO_SUSPEND` is set. `ahci_platform_resume_host()` optionally resets and reinitializes the controller after full suspend, re-enables PHYs when needed, and resumes libata. The higher-level `ahci_platform_suspend()` and `ahci_platform_resume()` simply bracket those host-level transitions with complete external-resource disable/enable.

## Dependencies
- Generic `libahci` entry points such as `ahci_save_initial_config()`, `ahci_reset_controller()`, `ahci_init_controller()`, `ahci_print_info()`, and `ahci_host_activate()`.
- Platform-device, devres, OF/DT, runtime PM, PHY, regulator, clock, and reset subsystems.
- `linux/ahci_platform.h` and `ahci.h` for host-private flags and structure layout.

## Integration Points
- Exported helpers are intended for SoC-specific AHCI front-end drivers to call during probe, shutdown, and PM callbacks.
- Device tree controls both topology and capability overrides through properties such as `hba-cap`, `ports-implemented`, child-node `reg`, and child-node `hba-port-cap`.
- `ahci_platform_ops` can be used directly as the port-ops table for platform AHCI implementations that do not need further port-level overrides.
- Runtime PM state is established in resource acquisition and refreshed on resume, so front-end drivers inherit that policy automatically.

## Risks
- Resource sequencing is strict; a platform-specific driver that enables resources out of order or calls host init without prior `ahci_platform_enable_resources()` can observe partially powered hardware.
- Firmware child-node mistakes can silently mask ports, mis-size `nports`, or drop PHY/regulator acquisition for valid ports.
- Per-port target regulators are not fully devm-managed and rely on the custom `ahci_platform_put_resources()` cleanup path, so ownership assumptions are delicate.
- Resume behavior depends on whether the previous suspend was full `PM_EVENT_SUSPEND`; platforms needing additional post-resume reinitialization must supply it elsewhere.
- The compatibility fallback to a single port when no child nodes exist is convenient but can hide incomplete firmware descriptions.

## Test and Build Signals
- PM-specific entry points are gated by `CONFIG_PM_SLEEP`; build coverage changes notably when PM is disabled.
- The file exports all major helpers, implying that correctness is validated indirectly by many platform drivers rather than by one monolithic module path.
- Runtime logs include invalid port numbers, missing enabled ports, clock/PHY acquisition failures, and 64-bit DMA enable failures, which are the main diagnostics exposed by this file itself.

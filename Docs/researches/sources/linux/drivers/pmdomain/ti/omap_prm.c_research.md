# Research: sources/linux/drivers/pmdomain/ti/omap_prm.c

## Purpose
This driver exposes OMAP/AM PRM hardware instances as generic PM domains and reset controllers. It contains SoC-specific PRM instance tables for OMAP4, OMAP5, DRA7, AM3, and AM4 and programs PRM power-state and reset registers.

## Important APIs/data structures
- `enum omap_prm_domain_mode` names OFF, RETENTION, ON_INACTIVE, and ON_ACTIVE states.
- `struct omap_prm_domain_map` describes supported power states and optional state-change/logic-retention bits.
- `struct omap_prm_data` is the main per-instance table entry: base address, name, clockdomain name, power-state offsets, reset offsets/maps, and flags.
- `struct omap_prm_domain` wraps a genpd around one PRM power domain.
- `struct omap_reset_data` wraps a reset-controller device around PRM reset registers.
- `omap_prm_domain_power_on/off()` implement genpd transitions; `omap_reset_assert/deassert/status()` implement reset-controller operations.

## Control flow
Probe matches the compatible to a SoC data table, maps the platform resource, finds the table entry whose `base` equals the resource start, then initializes an optional genpd if the DT node has `#power-domain-cells`. Power-on restores a saved `PWRSTCTRL` or sets an active/retention mode, then polls `PWRSTST` until `PRM_ST_INTRANSITION` clears. Power-off saves `PWRSTCTRL`, selects the lowest supported state, adjusts state-change and logic-retention bits, writes the register, and polls for transition completion. Reset initialization checks for controllable reset registers, validates platform clockdomain callbacks, builds a valid reset mask from the reset map, optionally asserts all `rst_map_012` lines, and registers the reset controller.

## Dependencies
The file depends on platform MMIO resources, OF match data, generic PM domains, reset-controller framework, PM clock helpers, polling helpers, and OMAP-specific `ti_prm_platform_data` callbacks for clockdomain lookup/idle control. It conditionally includes suspend support headers but most behavior is local to PRM operations.

## Integration points
The built-in platform driver matches `ti,*-prm-inst` nodes. Child/consumer devices attach through OF genpd and may get PM clock handling for `simple-pm-bus` nodes with clocks. Reset consumers use the same DT node with one reset cell. Platform data from OMAP clockdomain code is required when reset control needs clockdomain idle deny/allow.

## Risks
The table-driven base-address match is exact; DT resource mistakes select no PRM entry. Power-state bit programming is hardware-specific and flags such as `OMAP_PRM_RET_WHEN_IDLE`, `OMAP_PRM_ON_WHEN_STANDBY`, and `OMAP_PRM_HAS_NO_CLKDM` must match the SoC. `omap_prm_domain_power_off()` warns on transition timeout but returns success, which can hide failed low-power entry. Reset deassert relies on status bits and clockdomain callbacks; missing platform data causes reset initialization failure.

## Test/build signals
Build signal is `CONFIG_OMAP2PLUS_PRM=y` and successful built-in compilation. Runtime signals include PRM provider registration for nodes with `#power-domain-cells`, reset-controller registration for reset-capable entries, successful transition polling, and absence of timeout logs from power and reset operations. Simple-pm-bus consumers with clocks should attach and detach without PM clock leaks.

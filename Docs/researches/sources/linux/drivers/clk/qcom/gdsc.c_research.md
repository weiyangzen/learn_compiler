# Research: sources/linux/drivers/clk/qcom/gdsc.c

## Purpose
This file implements Qualcomm GDSC power-domain control on top of Linux generic PM domains. It translates static `struct gdsc` descriptions into live genpd providers, sequences GDSC enable/disable transitions, manages optional regulators and resets, and connects child GDSCs into parent power-domain topologies.

## Important APIs/data structures
- `enum gdsc_status`: internal `GDSC_OFF`/`GDSC_ON` state used for status polling and toggle helpers.
- `domain_to_gdsc()`: converts genpd callback input back to the owning `struct gdsc`.
- Core helpers:
  `gdsc_check_status()`, `gdsc_poll_status()`, `gdsc_update_collapse_bit()`, `gdsc_toggle_logic()`, `gdsc_hwctrl()`.
- Reset and retention helpers:
  `gdsc_deassert_reset()`, `gdsc_assert_reset()`, `gdsc_force_mem_on()`, `gdsc_clear_mem_on()`, `gdsc_deassert_clamp_io()`, `gdsc_assert_clamp_io()`, `gdsc_assert_reset_aon()`, `gdsc_retain_ff_on()`.
- Genpd callbacks:
  `gdsc_enable()`, `gdsc_disable()`, `gdsc_set_hwmode()`, `gdsc_get_hwmode()`.
- Registration interfaces:
  `gdsc_init()`, `gdsc_register()`, `gdsc_unregister()`, and `gdsc_gx_do_nothing_enable()`.

## Control flow
`gdsc_register()` is the entry point. It allocates onecell genpd storage, resolves optional regulators named by each `struct gdsc`, assigns the shared `regmap` and reset-controller pointer, then runs `gdsc_init()` for every domain.

`gdsc_init()` programs wait-state timing bits into each GDSC control register, optionally forces domains with `PWRSTS_ON` into the on state, synchronizes software with current hardware status, enables optional regulators when firmware already left the domain on, restores votable collapse bits, sets retain-FF/hardware-control mode when requested, forces retention memory bits according to current state, wires genpd callbacks, and finally calls `pm_genpd_init()`.

Runtime power-on uses `gdsc_enable()`. The callback optionally pulses software resets, handles clamp/reset-aon sequencing, calls `gdsc_toggle_logic(GDSC_ON)`, forces memory retention bits on for domains that support OFF, waits briefly for clock/memory timing, enables retain-FF, and optionally hands control to hardware trigger mode.

Runtime power-off uses `gdsc_disable()`. It can disable hardware-control mode first, clear forced memory-retention bits, skip collapse for retention-only domains, collapse the domain through `gdsc_toggle_logic(GDSC_OFF, domain->synced_poweroff)`, and reassert clamp IO if needed.

`gdsc_toggle_logic()` is the low-level transition helper. It enables the parent regulator before power-on, writes the collapse bit either through `gdscr` or alternate collapse-control registers, applies special delay rules for votable or hardware-controlled domains, polls status until the expected state is reached, and disables the regulator after successful power-off.

After initialization, `gdsc_register()` adds each domain as a subdomain of its explicit parent, the device PM domain, or every domain listed in `gdsc_desc->pd_list`, then exports the collection through `of_genpd_add_provider_onecell()`. `gdsc_unregister()` tears down the subdomain links and removes the provider. `gdsc_gx_do_nothing_enable()` supplies the special GPU GX no-op enable path while still turning on the parent regulator.

## Dependencies
- Linux regmap for all MMIO access.
- Generic PM domain APIs: `pm_genpd_init`, `pm_genpd_add_subdomain`, `pm_genpd_remove_subdomain`, `of_genpd_add_provider_onecell`.
- Regulator framework for optional supplies.
- Reset-controller framework via `reset_controller_dev`.
- Delay/time utilities: `udelay`, `ktime_get`, `ktime_us_delta`.
- Configuration contract from `gdsc.h`.

## Integration points
- Qualcomm clock-controller drivers populate `struct gdsc` arrays and call this code either directly or through common clock-controller probe helpers.
- Device tree PM domain consumers attach through the provider created by `of_genpd_add_provider_onecell()`.
- Parent/child power topology can come from explicit `gdsc->parent`, the host device PM domain, or a `dev_pm_domain_list`.
- GPU drivers use `gdsc_gx_do_nothing_enable()` for the special GX shutdown-recovery case documented in the file comment.

## Risks
- Polling logic depends on matching the right status register path: `gdscr`, `gds_hw_ctrl`, or `CFG_GDSCR`. A wrong flag/offset pairing yields false-positive state reads.
- `gdsc_poll_status()` treats any nonzero return from `gdsc_check_status()` as success inside the loop; transient read errors can prematurely end polling if not prevented by regmap behavior.
- Votable domains intentionally skip polling on some power-off paths; misuse can hide incomplete collapses.
- Retention-only domains (`PWRSTS_RET_ON`) never software-collapse, so consumers must understand that "off" requests only remove explicit forced bits.
- Reset callback loops ignore individual reset op return codes, which means partial reset failures are not surfaced.

## Test/build signals
- Build signal: successful linking/export of `gdsc_register`, `gdsc_unregister`, and `gdsc_gx_do_nothing_enable` under `CONFIG_QCOM_GDSC`.
- Probe-time signals: successful optional regulator lookup, `pm_genpd_init()`, and `of_genpd_add_provider_onecell()`.
- Runtime signals: absence of `WARN(... "status stuck ...")`, successful power-domain attach by consumers, and correct on/off status polling under suspend/resume and driver probe/remove paths.

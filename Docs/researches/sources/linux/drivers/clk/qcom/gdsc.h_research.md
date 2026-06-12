# Research: sources/linux/drivers/clk/qcom/gdsc.h

## Purpose
This header defines Qualcomm's GDSC power-domain descriptor interface used by clock-controller drivers. It provides the `struct gdsc` shape, shared flag/state constants, the multi-domain registration wrapper `struct gdsc_desc`, and exported registration helpers implemented in `gdsc.c`.

## Important APIs/data structures
- `struct gdsc`: embeds `struct generic_pm_domain pd` and carries register offsets, wait timings, reset wiring, regulator supply name/handle, memory-retention register list, and behavior flags.
- Power-state bits:
  `PWRSTS_OFF`, `PWRSTS_RET`, `PWRSTS_ON`, plus convenience masks `PWRSTS_OFF_ON` and `PWRSTS_RET_ON`.
- Behavior flags:
  `VOTABLE`, `CLAMP_IO`, `HW_CTRL`, `SW_RESET`, `AON_RESET`, `POLL_CFG_GDSCR`, `ALWAYS_ON`, `RETAIN_FF_ENABLE`, `NO_RET_PERIPH`, `HW_CTRL_TRIGGER`.
- `struct gdsc_desc`: bundles a device, an array of `struct gdsc *`, domain count, and optional parent-domain list for bulk registration.
- Exported interfaces:
  `gdsc_register()`, `gdsc_unregister()`, and `gdsc_gx_do_nothing_enable()`.

## Control flow
The header itself has no runtime logic. Driver files statically initialize `struct gdsc` instances, place them in a `struct gdsc_desc` or `qcom_cc_desc`, and rely on `gdsc_register()`/`qcom_cc_probe()` to bind them into Linux generic power domains.

## Dependencies
- Linux PM domain core via `struct generic_pm_domain`.
- Forward-declared `regmap`, `regulator`, and `reset_controller_dev`.
- `CONFIG_QCOM_GDSC`: when disabled, the registration API degrades to stubs returning `-ENOSYS` or no-op behavior.

## Integration points
- Included by Qualcomm clock-controller drivers such as GCC/GPUCC drivers to describe local power switches.
- Consumed by `gdsc.c`, which interprets the fields and attaches callbacks into genpd.
- Interacts with reset-controller and regulator frameworks through fields populated by higher-level probe paths.

## Risks
- `struct gdsc` is configuration-dense; incorrect offsets, flags, or supported-state masks will produce subtle runtime power sequencing failures.
- Some flags are tightly coupled to hardware semantics (`POLL_CFG_GDSCR`, `HW_CTRL_TRIGGER`, `RETAIN_FF_ENABLE`); using them inconsistently with hardware layout can break status polling or retention behavior.
- The stubbed `!CONFIG_QCOM_GDSC` path can hide missing feature support until runtime on misconfigured builds.

## Test/build signals
- Compile-time signal is primarily successful inclusion and type compatibility across clock-controller drivers.
- Feature gating around `CONFIG_QCOM_GDSC` is a key build signal.
- Runtime validation depends on downstream probes successfully registering genpd providers and on power-domain consumers being able to attach by DT name.

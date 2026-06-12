# Research: sources/linux/drivers/pinctrl/actions/pinctrl-owl.c

## Purpose

`pinctrl-owl.c` is the shared Actions OWL pin controller implementation used by the S500, S700, and S900 SoC-specific data files. It binds Linux pinctrl, pinmux, pinconf, GPIO, and GPIO IRQ subsystems to a common register access layer, while leaving pad names, mux tables, GPIO port layouts, and pad-control encodings to `struct owl_pinctrl_soc_data`.

## Important APIs and data structures

- `struct owl_pinctrl` is the runtime driver state. It stores the device, `pinctrl_dev`, `gpio_chip`, raw spinlock, clock, SoC data pointer, MMIO base, parent IRQ count, and parent IRQ array.
- `owl_pinctrl_probe()` is the exported entry point consumed by SoC-specific platform drivers. It maps MMIO, enables the clock, registers pinctrl, collects platform IRQs, registers the GPIO chip, and stores driver data.
- `owl_pinctrl_ops` implements group enumeration and DT map conversion through `pinconf_generic_dt_node_to_map_all`.
- `owl_pinmux_ops` exposes functions and groups and programs mux register fields through `owl_set_mux()`.
- `owl_pinconf_ops` implements generic pin and group configuration callbacks for bias, Schmitt trigger, drive strength, and slew rate.
- `owl_gpio_irqchip` provides immutable irqchip callbacks for GPIO-backed interrupts.
- Low-level helpers `owl_update_bits()`, `owl_read_field()`, and `owl_write_field()` wrap read-modify-write and bitfield access against the MMIO base.

## Control flow

Probe allocates `struct owl_pinctrl`, maps the first platform resource, gets and enables the GPIO/MFP clock, initializes the raw spinlock, fills the global `owl_pinctrl_desc` with the SoC pin array, installs GPIO callbacks into `pctrl->chip`, and calls `devm_pinctrl_register()`. It then counts and stores parent IRQs with `platform_irq_count()` and `platform_get_irq()`, initializes GPIO/IRQ registration via `owl_gpio_init()`, and finally stores the platform driver data.

Pinctrl group and function queries are table lookups into `pctrl->soc`. Mux selection finds the requested function index inside the group's `funcs` array, computes the mux field mask/value from `mfpctl_shift` and `mfpctl_width`, and updates the group mux register under the raw spinlock.

Pin configuration maps generic pinconf parameters to pad-specific pull or Schmitt registers using `owl_pad_pinconf_reg()`. The shared driver reads or writes the bitfield, but delegates hardware encoding conversion to the SoC callbacks `padctl_val2arg` and `padctl_arg2val`.

Group configuration maps generic drive-strength and slew-rate parameters to group-level `drv_*` and `sr_*` fields. Drive strength is converted between 2/4/8/12 mA and the OWL enum values; slew rate is converted between boolean slow/fast encodings.

GPIO operations first translate a linear GPIO offset to an `owl_gpio_port` and per-port pin number. Requesting a GPIO enables output mode because GPIO mode has higher priority than alternate functions. Direction, get, set, and free all update port-local `outen`, `inen`, and `dat` registers under the raw spinlock.

IRQ setup maps each GPIO line to a parent interrupt in `gpio_irq->map`. The chained handler iterates SoC ports, filters ports associated with the triggering parent IRQ, reads pending bits, dispatches `generic_handle_domain_irq()`, and clears the pending bit. Both-edge interrupts are emulated by switching the configured single edge in `owl_gpio_irq_ack()`.

## Dependencies

The file depends on Linux driver core, clocks, MMIO helpers, platform devices, GPIO library, irqdomain/generic IRQ handling, raw spinlocks, pinctrl core, generic pinconf, pinmux, and pinctrl utility helpers. It includes `../core.h`, `../pinctrl-utils.h`, and `pinctrl-owl.h`. At runtime, DT/platform data must provide an MMIO resource, a clock, and IRQ resources matching the SoC port table.

## Integration points

SoC-specific files integrate by defining `struct owl_pinctrl_soc_data` and passing it to `owl_pinctrl_probe()`. Device tree nodes integrate through generic pinconf/pinctrl mapping and through compatible strings handled by the SoC platform drivers. GPIO consumers use the registered `gpio_chip`; IRQ consumers use the nested GPIO IRQ domain attached to that chip. The global `owl_pinctrl_desc` is populated per probe with SoC pins and device name before registration.

## Risks

- `owl_pinctrl_desc` is a static mutable descriptor; concurrent probing of multiple OWL pinctrl instances would share descriptor storage.
- `owl_get_group_name()`, `owl_get_group_pins()`, and related callbacks trust pinctrl core indexes and do not add explicit bounds checks.
- `get_group_mfp_mask_val()` uses `if (id > option_num)` rather than `>=`; this assumes table ordering and mux field width conventions are correct in each SoC table.
- Bitfield masks use `1 << width`, so invalid or too-large widths in SoC data would produce undefined or truncated masks.
- GPIO IRQ parent mapping assumes the number/order of platform IRQ resources matches `soc->ports`; `owl_gpio_init()` indexes `gpio_irq->parents[i]` for each port.
- Both-edge IRQ emulation depends on reading the current GPIO level during ack and can miss rapid transitions that occur around the edge flip.

## Test/build signals

Build coverage comes from compiling the Actions OWL pinctrl drivers with the matching SoC drivers. Useful validation signals include successful platform probe, `devm_pinctrl_register()` and `gpiochip_add_data()` success, no `WARN_ON(port == NULL)` paths during GPIO or IRQ activity, working generic pinconf DT parsing, and interrupt tests for level, single-edge, and emulated both-edge modes. Table mistakes in the SoC files usually surface as unsupported pinconf errors, wrong mux selection, failed GPIO offset translation, or broken parent IRQ dispatch.

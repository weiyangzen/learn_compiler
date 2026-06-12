# Research: sources/linux/drivers/power/supply/ab8500_charger.c

## Purpose

`ab8500_charger.c` is the AB8500/AB8505 charger-management driver. It exposes AC and USB charger `power_supply` devices, programs charger voltage/current/watchdog registers, handles charger and USB-link interrupts, and acts as the component master for the AB8500 battery-management stack by binding the fuel gauge, battery temperature, and charger algorithm subdrivers.

The driver is both a hardware register driver and an integration layer. It converts USB link status and battery-management policy into `ux500_charger` operations consumed by the charging algorithm, while reporting AC/USB presence, online state, voltage/current, CV status, VBUS collapse, and health to the power-supply core.

## Important APIs and Data Structures

- `struct ab8500_charger` is the central state object. It owns the parent AB8500 MFD pointer, IIO channels, `vddadc` regulator, AB8500 battery-management data, event flags, USB state, current limits, `ux500_charger` AC/USB wrappers, cached charger readings, USB PHY notifier, ordered workqueue, and all delayed/work items.
- `struct ab8500_charger_info` caches per-supply connection/online state, charger voltage/current, CV status, and watchdog expiry.
- `struct ab8500_charger_event_flags` records hardware failure conditions such as main charger not OK, thermal protection, VBUS overvoltage, USB charger not OK, watchdog expiry, VBUS collapse, and VBUS drop end.
- `struct ab8500_charger_usb_state` tracks USB stack state and negotiated current under a spinlock.
- `struct ab8500_charger_max_usb_in_curr` tracks USB-type-derived, requested, and calculated VBUS input-current limits.
- `ab8500_charger_ac_props` and `ab8500_charger_usb_props` define the exported power-supply properties.
- `ab8500_ac_chg_desc` and `ab8500_usb_chg_desc` register `ab8500_ac` and `ab8500_usb`.
- `ab8500_charger_component_drivers` lists `ab8500_fg_driver`, `ab8500_btemp_driver`, and `ab8500_chargalg_driver`; this file registers those subdrivers and then the charger driver.
- `ab8500_charger_irq[]` maps named platform IRQs to threaded handlers.
- Core `ux500_charger` callbacks are `ab8500_charger_ac_en()`, `ab8500_charger_usb_en()`, `ab8500_charger_*_check_enable()`, `ab8500_charger_watchdog_kick()`, and `ab8500_charger_update_charger_current()`.

## Control Flow

Probe allocates `struct ab8500_charger`, stores `ab8500_bm_data`, reads `autopower_cfg`, retrieves the AB8500 parent, acquires IIO channels for main charger and USB charger voltage/current, gets the `vddadc` regulator, initializes locks and work items, initializes charger hardware registers, registers AC and USB `power_supply` objects, requests all named IRQs, parses battery-management data with `ab8500_bm_of_probe()`, detects startup charger presence, builds component matches for the fuel-gauge, battery-temperature, and charger-algorithm devices, registers a USB PHY notifier, and adds the component master.

The component master `bind` path creates an ordered workqueue, detects already-attached AC/USB chargers, queues attach/type-detection work where needed, and calls `component_bind_all()`. The `unbind` path disables AC and USB charging, disables backup battery charging, destroys the workqueue, and unbinds the component children.

AC charging enable validates charger presence, enables the `vddadc` regulator, maps requested voltage/current to AB8500 register values, programs charger voltage/input/output currents with stepped current changes, enables the main charger, turns on the charge LED, marks AC online, and notifies the power-supply core. Disable handles early AB8500 watchdog quirks, shuts down or parks the charger, disables the LED and regulator, clears online/watchdog state, and notifies consumers.

USB charging enable follows the same broad pattern but also programs USB input current via `ab8500_charger_set_vbus_in_curr()`, honors USB-type/USB-stack/battery-voltage current caps, and schedules VBAT threshold monitoring. USB disable clears USB charger control, input/output current levels, regulator state, online/watchdog state, and the VBAT monitoring work.

Interrupt handlers are intentionally short. They set flags or queue work for AC detection, USB VBUS/type detection, USB link status, thermal status, USB charger-not-OK polling, watchdog expiry, VBUS drop recovery, and VBUS overvoltage polling. Worker functions then read AB8500 registers, update cached state, adjust current limits, and call `ab8500_power_supply_changed()`.

USB integration runs through both hardware link-status reads and USB PHY notifications. Link status is decoded in `ab8500_charger_max_usb_curr()` to derive current limits for standard hosts, charging hosts, dedicated chargers, ACA states, invalid links, and legacy charger cases. USB PHY VBUS notifications update `usb_state`, derive a current in microamps, and queue state-change work that gates charging based on configured/suspend/resume/reset states.

PM suspend flushes/cancels outstanding work and returns `-EAGAIN` if a current-stepping session is in progress. Resume restarts watchdog/HW-failure/VBUS-drop checks when the corresponding flags still require service.

## Dependencies

- Linux power-supply class and `ux500_charger` interfaces from the AB8500 battery-management headers.
- AB8500 MFD register access through `abx500_get_register_interruptible()`, `abx500_set_register_interruptible()`, and mask/set helpers.
- AB8500/AB8505 revision helpers and register definitions from MFD AB8500 headers and `ab8500-bm.h`.
- IIO channels named `main_charger_v`, `main_charger_c`, `vbus_v`, and `usb_charger_c`, with main charger channels skipped for AB8505.
- `vddadc` regulator.
- USB PHY notifier support.
- Component framework for coordinating `ab8500_fg`, `ab8500_btemp`, and `ab8500_chargalg`.
- Platform IRQ names matching `ab8500_charger_irq[]`.

## Integration Points

- Exposes `ab8500_ac` and `ab8500_usb` power supplies with `supplied_to` entries for `ab8500_chargalg`, `ab8500_fg`, and `ab8500_btemp`.
- Supplies `ux500_charger` operation callbacks to the charger algorithm component.
- Reads battery voltage from external power supplies, expected to be `ab8500_fg`, to adjust USB current around the low-VBAT threshold.
- Uses USB PHY VBUS notifications to respect USB enumeration/current negotiation.
- Parses shared battery-management data through `ab8500_bm_of_probe()` and removes it during failure/remove paths.
- Registers the AB8500 component subdrivers from this module, so this file controls the load/unload lifetime of the local AB8500 BM stack.

## Risks

- Current stepping touches hardware gradually and is protected only by targeted locks and an atomic session counter; suspend during stepping is explicitly rejected with `-EAGAIN`.
- Several paths rely on hardware timing and delayed polling for VBUS debounce, USB link status, VBUS drop recovery, and early AB8500 watchdog bugs.
- The USB notifier comments indicate known mismatch between expected PHY notifications and current units; the driver fabricates some USB state from reported current.
- `ab8500_charger_ac_check_enable()` calls the AC enable callback through `&di->usb_chg`, which is suspicious because the callback uses container conversion for AC charger state.
- Power-supply notification handles may be null on configurations that do not register AC charging; helper wrappers guard some but not all direct sysfs-notify sites.
- Error recovery must keep `ab8500_bm_of_probe()`, USB PHY notifier, component master, and workqueue lifetimes balanced.

## Test and Build Signals

- Built by `obj-$(CONFIG_AB8500_BM) += ab8500_bmdata.o ab8500_charger.o ab8500_fg.o ab8500_btemp.o ab8500_chargalg.o` in `sources/linux/drivers/power/supply/Makefile`.
- Requires a configuration that enables AB8500 battery management plus the MFD, IIO, regulator, USB PHY, and component-framework dependencies implied by included headers and linked objects.
- Useful compile smoke target is a kernel build of `drivers/power/supply/ab8500_charger.o` with `CONFIG_AB8500_BM` enabled.
- Runtime validation needs AB8500/AB8505 hardware or a register-level test harness, with checks for AC/USB power-supply properties, IRQ-driven plug/unplug handling, USB current negotiation, watchdog refresh, suspend/resume, and clean component bind/unbind.

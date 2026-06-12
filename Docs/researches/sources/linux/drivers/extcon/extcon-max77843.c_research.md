# Research: sources/linux/drivers/extcon/extcon-max77843.c

## Purpose
This file implements the extcon provider for the Maxim MAX77843 MUIC block. It detects micro-USB accessories and charger types through the MAX77843 MUIC status registers, switches the internal MUIC data path, controls OTG VBUS through the charger regmap, and publishes cable state through the extcon framework.

## Important APIs/Data Structures
- `struct max77843_muic_info` is the driver state: parent `max77693_dev`, MUIC extcon device, mutex, interrupt work, delayed boot detection work, cached status registers, previous ADC/charger/GND cable types, and IRQ category flags.
- `max77843_extcon_cable[]` declares the visible extcon IDs: USB device, USB host, SDP/DCP/CDP/fast/slow chargers, MHL display, dock, and jig.
- `max77843_muic_irq_chip` and `max77843_muic_irq[]` describe the nested MUIC regmap IRQ chip and the per-source IRQ names used by `devm_request_threaded_irq()`.
- `max77843_muic_set_path()` updates `CONTROL1` and `CONTROL2` to select USB/UART/open routing, manual BC1.2 behavior, CP enable, and low-power state.
- `max77843_charger_set_otg_vbus()` updates the charger `CHG_CNFG_00` mode bits to enable or disable OTG boost for USB host mode.

## Control Flow
Probe allocates `max77843_muic_info`, initializes a dummy I2C client and regmap for the MUIC address, registers the MUIC regmap IRQ chip, disables automatic USB/factory switching, allocates and registers the extcon device, sets ADC debounce, reads initial status for a UART jig path override, logs the MUIC ID, clears pending interrupts, requests each nested IRQ, and schedules delayed cable detection after `DELAY_MS_DEFAULT`.

Interrupts enter `max77843_muic_irq_handler()`, which maps the virq back to a MUIC IRQ number and records whether ADC or charger handling is needed. The actual register read and extcon updates run in `max77843_muic_irq_work()` under `info->mutex`. Boot-time delayed detection follows the same handler path by reading `STATUS1..STATUS3` and invoking the ADC and charger handlers for already-attached cables.

Cable classification is split by group in `max77843_muic_get_cable_type()`. ADC cables use `prev_cable_type` to identify detach events when ADC becomes open; charger cables use `prev_chg_type`, including special handling for charger-on-GND and charger-on-SmartDock cases; GND accessories combine ADC1K and VBVolt with a synthetic offset to distinguish USB host, USB host with VBUS, MHL, and MHL with VBUS.

## Dependencies
- Linux extcon provider APIs for state publication.
- MAX77843/MAX77693 MFD definitions, parent regmaps, charger regmap, IRQ number, and IRQ data storage.
- I2C dummy-client support for the MUIC subaddress.
- Regmap and regmap IRQ support for register access and nested IRQ dispatch.
- Workqueue and mutex APIs to move register/notification work out of hard IRQ context.

## Integration Points
- Binds as a platform driver named `max77843-muic` with OF compatible `maxim,max77843-muic`; registered through `subsys_initcall()`.
- Consumes parent MFD state via `dev_get_drvdata(pdev->dev.parent)`.
- Publishes `EXTCON_USB`, `EXTCON_USB_HOST`, charger classes, `EXTCON_DISP_MHL`, `EXTCON_DOCK`, and `EXTCON_JIG` to USB, charger, display, and accessory consumers.
- Registers a regmap IRQ chip on `max77843->irq` and stores it in `max77843->irq_data_muic`.

## Risks
- The previous-cable caches are required for detach classification; stale cache values can cause the wrong extcon ID to be cleared.
- GND accessory detection depends on combined ADC1K and VBVolt bits. Any change in status bit definitions or shifting can misclassify MHL versus host mode.
- `max77843_charger_set_otg_vbus()` does not check `regmap_update_bits()` return values, so OTG VBUS failures may be silent.
- Probe error paths manually remove the regmap IRQ chip and unregister the dummy I2C device; ordering must stay aligned with allocation order.
- Only ADC and charger categories are acted on; INT3 events are deliberately ignored except for scheduling work.

## Test/Build Signals
- Build coverage requires the MAX77843/MAX77693 MFD headers and extcon provider enabled.
- Runtime smoke signals are successful MUIC ID logging, no probe cleanup path, IRQ registration for all entries in `max77843_muic_irqs[]`, and initial delayed detection producing the expected extcon uevents.
- Regression tests should cover USB host GND attach/detach with OTG VBUS, MHL with and without charger VBUS, SmartDock charging, USB SDP/CDP/DCP/fast/slow charger classifications, UART/USB jig routing, and suspend-time IRQ behavior implied by `IRQF_NO_SUSPEND`.

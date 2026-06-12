# Research: sources/linux/drivers/extcon/extcon-max8997.c

## Purpose
This file implements the extcon provider for the Maxim MAX8997 MUIC. It detects micro-USB accessories and charger classes through MAX8997 MUIC status registers, switches the shared USB/UART/audio pins, and reports cable state to the kernel through extcon.

## Important APIs/Data Structures
- `struct max8997_muic_info` stores the MUIC I2C client, extcon device, previous ADC and charger cable types, two cached status bytes, IRQ work, platform data, delayed boot detection work, and selected USB/UART switch paths.
- `muic_irqs[]` maps MAX8997 MUIC and PMIC charger interrupts to names and virqs.
- Accessory, cable-group, USB-role, and charger enums define the decoder inputs and the extcon actions taken by the driver.
- `max8997_extcon_cable[]` exposes USB, USB host, charger subclasses, MHL, dock, and jig connectors.
- `max8997_muic_set_path()` writes `CONTROL1` and `CONTROL2` to route COMP/COMN pins and control low-power/charge-pump state.

## Control Flow
Probe allocates state, initializes work with `devm_work_autocancel()`, maps parent IRQ-domain entries to virqs, requests threaded IRQs, registers the extcon device, applies optional platform initialization register writes, chooses default USB/UART switch paths and delayed-detection timeout, reads initial status for UART jig routing, configures ADC debounce, and schedules delayed cable detection.

IRQ handling is two-stage. `max8997_muic_irq_handler()` stores the virq and schedules `irq_work`; `max8997_muic_irq_work()` maps that virq back to a hardware IRQ, reads `STATUS1` and `STATUS2`, and dispatches to either ADC accessory handling or charger handling under the mutex. Boot-time delayed detection uses `max8997_muic_detect_dev()` to read status and run both handlers if corresponding cables are already attached.

ADC handling maps ground to USB host, MHL ADC to display, factory USB modes to USB device plus SDP charger, AV/UART-on modes to dock, and UART-off to jig/UART path. Charger handling maps charger type bits to SDP/CDP/DCP/slow/fast extcon states, with USB charger detection only treated as USB device if ADC remains open.

## Dependencies
- MAX8997 MFD core, private register definitions, IRQ domain, and platform data.
- Extcon provider API for cable publication.
- MAX8997 register helpers such as `max8997_update_reg()`, `max8997_bulk_read()`, and `max8997_write_reg()`.
- Workqueues, threaded IRQs, mutexes, and optional board/platform initialization data.

## Integration Points
- Binds as platform driver `max8997-muic` and module alias `platform:max8997-muic`.
- Consumes parent MFD state through `dev_get_drvdata(pdev->dev.parent)` and parent platform data through `dev_get_platdata(max8997->dev)`.
- Emits extcon state for USB gadget/host, charger consumers, MHL display, dock, and factory jig users.
- Uses `irq_create_mapping(max8997->irq_domain, ...)` to integrate MUIC and PMIC charger IRQs exposed by the parent device.

## Risks
- Detach events rely on `prev_cable_type` and `prev_chg_type`; incorrect previous state can clear the wrong extcon signal.
- The charger USB path check masks an already-shifted ADC value with `STATUS1_ADC_MASK`, which is fragile because the mask belongs to the unshifted register field.
- Platform-data register initialization writes are not checked for errors.
- The driver has no explicit remove callback, so delayed work and IRQ cleanup rely on devm/autocancel behavior and driver core cleanup.
- Unsupported accessory ADC values return `-EAGAIN`; callers log failures, which can be noisy for intentionally ignored accessories.

## Test/Build Signals
- Build requires MAX8997 MFD definitions, IRQ domain support, and extcon provider support.
- Runtime validation should confirm virq mapping for all entries in `muic_irqs[]`, successful extcon registration, correct initial delayed detection after the configured delay, and correct path selection for board-specific `path_usb`/`path_uart`.
- Important test cases include USB host ground, USB device factory modes, UART jig, AV/carkit dock, MHL, each charger type, charger attach/remove through PMIC IRQs, and cold-plug cable detection during boot.

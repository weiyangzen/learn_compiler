# Research: sources/linux/drivers/power/supply/wm831x_power.c

## Purpose
This WM831x PMIC power driver exposes wall, USB, and optional battery supplies, configures battery charging from platform data, handles PMIC charger/power-source IRQs, and optionally follows USB PHY current-limit notifications.

## Important APIs and Data Structures
- `struct wm831x_power` stores WM831x handle, wall/USB/battery supplies, descriptors and names, `have_battery`, optional USB PHY, and notifier block.
- Charge configuration tables (`trickle_ilims`, `vsels`, `fast_ilims`, `eoc_iterms`, `chg_times`) map platform-data values to register fields.
- Wall and USB descriptors expose `ONLINE` and `VOLTAGE_NOW`; battery exposes `STATUS`, `ONLINE`, `VOLTAGE_NOW`, `HEALTH`, and `CHARGE_TYPE`.
- `wm831x_bat_irqs[]` lists charger events that notify battery state changes.

## Control Flow
Probe allocates state, generates names, applies battery configuration best-effort, registers wall and USB supplies, detects whether charger is enabled, conditionally registers a battery supply, requests SYSLO, power-source, and battery charger IRQs, and optionally registers a USB PHY notifier. Property callbacks read PMIC status, charger status, or AUXADC channels. IRQ handlers notify affected supplies, and the USB PHY notifier maps requested USB current limits to the closest supported WM831x limit field. Remove unregisters the USB notifier and frees all requested IRQs.

## Dependencies
The driver depends on WM831x MFD core/PMU/AUXADC/platform-data APIs, the USB PHY notifier API, platform IRQ names, and the power-supply core.

## Integration Points
It binds as platform driver `wm831x-power`. PMIC platform data controls charger policy and instance-specific naming. USB PHY integration uses a `phys` phandle and updates `WM831X_POWER_STATE` current limit bits.

## Risks
Most charger configuration failures are logged but do not block registration. The IRQ request path uses non-devm `request_threaded_irq()` and manual cleanup; any mismatch in mapped versus raw IRQ numbers can affect cleanup. Battery supply registration is skipped if `WM831X_CHG_ENA` is not set, so systems with disabled charger policy expose only wall/USB supplies.

## Test and Build Signals
Build requires WM831x MFD, USB PHY, and power-supply support. Runtime tests should cover wall/USB online and voltage reporting, battery charger state and health mappings, IRQ notifications, USB current-limit notifier behavior, optional missing USB PHY, and remove-time IRQ cleanup.

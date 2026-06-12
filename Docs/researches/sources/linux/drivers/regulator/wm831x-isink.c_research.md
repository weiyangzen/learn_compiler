# Research: sources/linux/drivers/regulator/wm831x-isink.c

## Purpose
This file implements WM831x current sink regulators. These are modeled as `REGULATOR_CURRENT` devices with programmable current limits and two-stage enable sequencing.

## Important APIs and Data Structures
- `struct wm831x_isink` stores the generated name, descriptor, control register, parent WM831x pointer, and registered regulator.
- `wm831x_isink_ops` provides enable, disable, is-enabled, current-limit set, and current-limit get operations.
- `wm831x_isink_enable()` first sets the current sink enable bit and then the drive bit.
- `wm831x_isink_irq()` reports overcurrent conditions through the regulator notifier chain.

## Control Flow
Probe obtains the parent WM831x and platform data, validates that init data exists for the selected current sink, allocates state, reads the register resource, builds the `ISINK%d` descriptor, registers the current regulator, requests the translated IRQ, and stores driver data.

Enable sets `WM831X_CS1_ENA` and then `WM831X_CS1_DRIVE`; if drive enable fails, it rolls back the enable bit. Disable clears drive first, then enable. The enabled query requires both bits to be set.

## Dependencies
- WM831x MFD core, register definitions, regmap, IRQ translation, and platform data.
- Current-limit table `wm831x_isinkv_values` from WM831x regulator headers.
- Regulator framework current-limit regmap helpers.
- Platform register and IRQ resources.

## Integration Points
- Platform driver name and alias are `wm831x-isink`.
- The regulator type is `REGULATOR_CURRENT`, suitable for LED/current-sink consumers.
- Platform data provides init constraints for each current sink.
- Overcurrent notification integrates with regulator consumers through `REGULATOR_EVENT_OVER_CURRENT`.

## Risks
- Probe returns `-ENODEV` when platform data or per-sink init data is absent, so DT-less board setup must be complete.
- The code computes `id` using `ARRAY_SIZE(pdata->isink)` before checking `pdata` for NULL, relying on compile-time array sizing but still making the expression visually fragile.
- Enable rollback handles drive failure but not notification to higher-level LED users beyond the return code.
- IRQ trigger polarity is fixed to rising edge and oneshot.

## Test and Build Signals
- Build requires WM831x MFD and regulator current support.
- Probe tests should cover missing pdata, missing register resource, registration failure, and IRQ request failure.
- Runtime tests should verify current limit selector programming, two-stage enable/disable, and overcurrent notifier delivery.

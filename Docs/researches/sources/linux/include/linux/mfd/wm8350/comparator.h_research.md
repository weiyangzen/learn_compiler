# Research: sources/linux/include/linux/mfd/wm8350/comparator.h

## Purpose
This header defines the WM8350 AUXADC and generic comparator interface. It provides register addresses, bit masks for digitiser control/readback/comparator thresholds, logical AUXADC channel IDs, comparator-related interrupt numbers, and the exported AUXADC read helper prototype.

## Important APIs/Data Structures
The key function is `wm8350_read_auxadc(struct wm8350 *wm8350, int channel, int scale, int vref)`, which reads a selected AUXADC channel with scale and reference options. The header forward-declares `struct wm8350`.

Macro groups cover `DIGITISER_CONTROL_1/2`, AUX1-AUX4 readback, USB/LINE/BATT/chip-temperature readback masks, generic comparator enable bits, comparator source/greater-than/threshold fields, and IRQ IDs for AUXADC data-ready, four digital comparators, and system thermal/comparator failures. `WM8350_AUX_COEFF` documents the conversion coefficient for USB/LINE/BATT voltage calculations.

## Control Flow
The header has no implemented flow. The implied flow for a conversion is: select one or more AUXADC channels, trigger polling or continuous conversion through digitiser control fields, wait for data-ready signaling, then read and mask a readback register. Comparator flow configures a source, threshold, comparison direction, enables the comparator, and handles its IRQ.

## Dependencies
The file has no direct includes. It depends on the WM8350 core for register access, completion/locking around AUXADC operations, and IRQ registration.

## Integration Points
AUXADC readings integrate with hwmon, power-supply voltage reporting, charger logic, and thermal monitoring. Comparator IRQ constants share the global WM8350 IRQ namespace defined around the core header.

## Risks
Channel, scale, and reference parameters are plain integers; callers must use valid combinations for the selected input. The conversion coefficient is tailored to USB/LINE/BATT scaling and should not be applied blindly to all channels. Comparator thresholds are 12-bit fields, so out-of-range values can be truncated.

## Test/Build Signals
Build signals include successful compilation of consumers calling `wm8350_read_auxadc`. Runtime signals include valid AUXADC data-ready completion, plausible voltage/temperature readings, comparator IRQ delivery, and serialized AUXADC access without timeout or stale readback values.

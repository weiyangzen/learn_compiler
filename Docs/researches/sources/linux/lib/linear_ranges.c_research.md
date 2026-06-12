# Research: sources/linux/lib/linear_ranges.c

## Purpose
This file implements generic helpers for mapping between selector indexes and values across one or more linear ranges, commonly used by drivers for voltage, frequency, or register tables.

## Important APIs/Data Structures
- `linear_range_values_in_range()` and `_array()` count selector slots.
- `linear_range_get_max_value()`, `linear_range_get_value()`, and `_array()` map selectors to values.
- `linear_range_get_selector_low()`/`_array()` find the closest selector whose value is less than or equal to a target.
- `linear_range_get_selector_high()`/`_array()` find the closest selector whose value is greater than or equal to a target.
- `linear_range_get_selector_within()` clamps a target into one range.

## Control Flow
- Single-range helpers validate bounds, compute values as `min + (selector - min_sel) * step`, and handle zero-step ranges explicitly.
- Array helpers scan ranges in order and stop when an exact containing range is found or when a high-range candidate satisfies the request.
- Low selector lookup keeps scanning after below-target ranges so later ranges can provide a better match.
- Within lookup clamps below-min to `min_sel` and above-max to `max_sel`.

## Dependencies
- Includes errno, export, kernel math helpers, `<linux/linear_range.h>`, and module metadata.
- Uses `DIV_ROUND_UP` for high-selector rounding.

## Integration Points
- Exported GPL helper library for driver subsystems that model discrete hardware settings as linear ranges.
- Integrates with range definitions usually declared in driver tables rather than allocated dynamically.

## Risks
- The helpers assume ranges are valid and generally ordered when array variants are used; malformed arrays can return surprising selectors.
- Integer overflow is possible if `min`, selector distance, and `step` exceed `unsigned int` capacity.
- Zero-step ranges require special handling and are easy to mishandle in new helpers.

## Test/Build Signals
- Build signal: module compiles and exports all `linear_range_*` symbols.
- Runtime signal: driver tests or table users resolve selectors at range boundaries, gaps, and zero-step ranges correctly.

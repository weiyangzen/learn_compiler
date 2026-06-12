# Research: sources/linux/drivers/auxdisplay/line-display.h

## Purpose
Declares the public interface for the generic line-display core, including segment-map types, callback contract, and the `struct linedisp` layout used by hardware drivers.

## Important APIs/data structures
- `enum linedisp_map_type`: distinguishes 7-segment and 14-segment character mapping.
- `struct linedisp_map`: wraps either segment conversion table plus size metadata.
- `struct linedisp_ops`: hardware contract containing optional `get_map_type()` and mandatory non-sleeping `update()` callback.
- `struct linedisp`: embeds a `struct device`, scrolling timer, mapping pointer, current visible buffer, full message, geometry, scroll parameters, and instance ID.
- Public registration/attachment API declarations.

## Control flow
- The header defines the ownership model: hardware drivers either embed `struct linedisp` directly and call `linedisp_register()`, or attach one to an existing device with `linedisp_attach()`.
- `update()` is intentionally constrained to non-sleeping behavior because the core may call it from timer context when scrolling.

## Dependencies
- Depends on the device core, timer types, and segment-map helper headers.
- Consumed by all line-display-capable auxdisplay drivers.

## Integration points
- The `map` union lets user-space override conversion tables via the core’s sysfs implementation without the hardware driver understanding individual glyph encodings.
- The embedded `struct device` is the basis for the child-device registration path.

## Risks
- The interface relies on drivers honoring the “must not sleep” rule for `update()`, but nothing in the type system enforces it.
- Exposing message buffers and map pointers in the public struct makes accidental out-of-core mutation possible for drivers.

## Test/build signals
- Compile-time coupling across multiple consumers makes interface regressions obvious.
- Runtime registration success is visible through either attached sysfs attributes or child `linedisp.N` devices.

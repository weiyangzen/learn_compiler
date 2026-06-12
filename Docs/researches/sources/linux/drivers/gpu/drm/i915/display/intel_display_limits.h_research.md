# Research: sources/linux/drivers/gpu/drm/i915/display/intel_display_limits.h

## Purpose
This header defines the core fixed display identifier enums for pipes, transcoders, planes, ports, HPD pins, AUX channels, and color blocks. These identifiers underpin array sizes, bit masks, register macros, and iteration throughout the i915 display subsystem.

## Important APIs/Data Structures
- `enum pipe`: fixed pipe identifiers A-D and `I915_MAX_PIPES`.
- `enum transcoder`: fixed pipe-mapped transcoders A-D plus EDP and DSI aliases.
- `enum i9xx_plane_id`: legacy global plane IDs.
- `enum plane_id`: per-pipe plane IDs, cursor, max plane count, and pre-SKL aliases.
- `enum port`: physical/logical display ports, Type-C aliases, Xe LPD remapped D/E aliases, and `I915_MAX_PORTS`.
- `enum hpd_pin`: hotplug pin identifiers including legacy, DDI, and Type-C pins.
- `enum aux_ch`: AUX channel identifiers, Type-C aliases, and Xe LPD remapped aliases.
- `enum intel_color_block`: plane color pipeline block IDs.

## Control Flow
The header contains no runtime flow. It establishes enum values used by loops, masks, and register-offset calculations across the display subsystem.

## Dependencies
- No external includes; it is a foundational display header.

## Integration Points
- Included by `intel_display.h`, `intel_display_device.h`, `intel_display_core.h`, and `intel_display_irq.h`.
- Register macros and runtime masks rely on fixed enum values and aliases.
- Platform descriptor arrays size fields with `I915_MAX_PIPES`, `I915_MAX_TRANSCODERS`, and `I915_MAX_PORTS`.

## Risks
- Comments explicitly require stable pipe and transcoder values; changing them would break 1:1 pipe/transcoder assumptions and register indexing.
- Aliases such as Type-C ports and DSI transcoders make enum values context-sensitive; call sites must understand the active platform layout.
- `I915_MAX_PLANES` includes potentially unused per-pipe slots on some platforms, so loops must use plane masks or runtime counts where required.

## Test/Build Signals
- Broad compile coverage validates array sizing and enum references.
- Runtime validation comes indirectly through pipe/port/plane enumeration, register access, hotplug mapping, and AUX channel operation across platforms.

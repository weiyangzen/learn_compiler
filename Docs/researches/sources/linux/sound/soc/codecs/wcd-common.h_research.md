# Research: sources/linux/sound/soc/codecs/wcd-common.h

## Purpose

`wcd-common.h` declares shared data structures and helper APIs used by Qualcomm WCD SoundWire codec drivers. It keeps micbias storage, SoundWire channel descriptors, component operations, and common bus/interrupt functions in one reusable interface.

## Important APIs and Data Structures

- `WCD_MAX_MICBIAS` defines the four-entry micbias array limit.
- `struct wcd_sdw_ch_info` stores SoundWire port number, codec channel mask, and master channel mask.
- `WCD_SDW_CH()` initializes `struct wcd_sdw_ch_info` array entries with matching codec/master channel masks.
- `struct wcd_common` stores a device pointer, maximum micbias count, raw micbias millivolts, and encoded micbias vout controls.
- `wcd_sdw_component_ops` exposes bind/unbind runtime-PM setup for SoundWire component devices.
- Function declarations cover micbias conversion/parsing, SoundWire slave status updates, bus configuration, and nested interrupt handling.

## Control Flow

Consumers include this header, define their SoundWire channel maps with `WCD_SDW_CH()`, initialize `struct wcd_common`, then call the helpers from probe, SoundWire status callbacks, bus configuration callbacks, and interrupt callbacks. The implementation lives in `wcd-common.c`.

## Dependencies

The header forward-declares `struct device`, `struct sdw_slave`, `struct sdw_bus_params`, `struct irq_domain`, and `enum sdw_slave_status` so consumers do not need full SoundWire and device headers just to compile declarations. Consumers still need the full definitions where they dereference those types or call SoundWire APIs.

## Integration Points

- SoundWire codec front-ends can register `wcd_sdw_component_ops` with the component framework.
- Device-specific codecs share the micbias array format and parser rather than duplicating DT parsing.
- Interrupt callback users supply codec-specific status register addresses while sharing the nested IRQ drain loop.

## Risks

- The header does not enforce that `struct wcd_common.max_bias` is within `WCD_MAX_MICBIAS`; callers must clamp it before parsing.
- `WCD_SDW_CH()` assumes codec and master channel masks start equal; drivers with asymmetric channel assignment must override `master_ch_mask`.
- No compile-time guard prevents use of the SoundWire helper declarations when the corresponding implementation is not linked.

## Test and Build Signals

Build signals include successful inclusion from SoundWire codec drivers without type redefinition conflicts and symbol linkage to `wcd-common.c`. Runtime validation should confirm that channel maps initialized through `WCD_SDW_CH()` match the codec's advertised ports and that micbias arrays are populated only within the four-entry limit.

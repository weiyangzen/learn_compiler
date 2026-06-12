# Research: sources/linux/include/linux/virtio_features.h

## Purpose
Provides helpers for storing and manipulating virtio feature bits as fixed-size 64-bit arrays. It supports the expanded feature space used by virtio core and transports.

## Important APIs/Data Structures
Defines `VIRTIO_FEATURES_U64S`, `VIRTIO_FEATURES_BITS`, `VIRTIO_BIT`, `VIRTIO_U64`, and `VIRTIO_DECLARE_FEATURES`. Inline helpers validate feature indexes, test, set, clear, zero, copy, compare, import from a 64-bit value, and compute `andnot` on feature arrays.

## Control Flow
Virtio devices and drivers declare feature arrays, fill them from transport values, manipulate bits during negotiation, compare accepted sets, and mask unsupported or debug-filtered bits.

## Dependencies
Includes bits, bug, and string helpers. It depends on `WARN_ON_ONCE` for out-of-range detection and `mem*` helpers for array operations.

## Integration Points
Used by `virtio.h`, `virtio_config.h`, transports, and drivers that need feature negotiation beyond a single 64-bit word.

## Risks
Out-of-range bit access is warned but returns false or no-op, so logic bugs can degrade features silently after a warning. Array size is fixed at two u64s in this header; changing it affects storage in `virtio_device`. Copy/equality assume identical array lengths.

## Test/Build Signals
Build signals are virtio core and transport builds. Unit-style tests should cover bit indexes around 0, 63, 64, and the maximum, plus copy/equality/andnot behavior and import from legacy 64-bit feature values.

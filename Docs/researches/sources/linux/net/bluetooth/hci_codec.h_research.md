# Research: sources/linux/net/bluetooth/hci_codec.h

## Purpose
`hci_codec.h` declares the HCI codec discovery and cleanup helpers implemented in `hci_codec.c`.

## Important APIs/data structures
It exposes `hci_read_supported_codecs()`, `hci_read_supported_codecs_v2()`, and `hci_codec_list_clear()`. The functions operate on `struct hci_dev` and `struct list_head` supplied by Bluetooth HCI core includes.

## Control flow
The header has no executable flow. It separates callers from the codec response parsing implementation and allows HCI initialization code to choose legacy or v2 codec discovery.

## Dependencies
Callers must include or already know `struct hci_dev` and `struct list_head`. The implementation is always part of `bluetooth.o` according to the Bluetooth Makefile.

## Integration points
HCI core uses the read functions during controller setup and the clear function during codec list teardown. The data populated by the implementation is consumed by higher-level Bluetooth management and audio paths outside this subset.

## Risks
Any prototype change must be synchronized with HCI core callers and `hci_codec.c`. Because there are no disabled-feature stubs, the Makefile must continue linking `hci_codec.o` whenever callers are built.

## Test/build signals
Build success confirms declarations match implementation. Runtime validation is tied to successful codec list population and cleanup on HCI device lifecycle events.

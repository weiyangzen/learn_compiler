# Research: sources/linux/drivers/input/tablet/hanwang.c

## Purpose
This file implements a USB driver for Hanwang Art Master tablets. It decodes tablet, pen, eraser, cursor, and pad reports into Linux input events.

## Important APIs/Data Structures
`struct hanwang` stores the report buffer, input device, USB device, interrupt URB, feature pointer, current tool/id, and naming data. `struct hanwang_features` describes product ID, tablet type, packet length, coordinate limits, tilt limits, and pressure range. Main callbacks are `hanwang_probe`, `hanwang_disconnect`, `hanwang_open`, `hanwang_close`, `hanwang_irq`, and `hanwang_parse_packet`.

## Control Flow
Probe matches product features, allocates coherent packet storage and URB, configures event/key/abs/msc capabilities, sets ABS ranges from the feature table, fills the interrupt URB, and registers input. IRQ success calls `hanwang_parse_packet()`, which handles tool proximity, pen/eraser data packets, wheel/pad packets, and tablet-type-specific pressure layouts before syncing.

## Dependencies
The driver depends on USB input helpers, coherent DMA buffers, interrupt URBs, input core reporting, big-endian coordinate decoding, and a vendor/interface-class match rule.

## Integration Points
The USB match macro filters Hanwang vendor plus HID-like interface class/subclass/protocol. Events are delivered through the input subsystem with MSC serial values identifying the tablet or pad path.

## Risks
Feature detection is based on product ID after a broad interface match. Art Master II has special handling that forces pen state and rejects pad packets. Packet parsing assumes fixed feature table lengths and device-specific bit packing.

## Test/Build Signals
Build follows `CONFIG_TABLET_USB_HANWANG`. Runtime signals include feature-table match, correct ABS maximums for the product, URB resubmission after packets, pen/eraser proximity events, and pad button/wheel events where supported.

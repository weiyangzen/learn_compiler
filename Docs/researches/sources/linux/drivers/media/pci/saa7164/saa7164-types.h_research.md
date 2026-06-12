# Research: sources/linux/drivers/media/pci/saa7164/saa7164-types.h

## Purpose
This header defines firmware-facing SAA7164 descriptor, command, bus, streaming, buffer, encoder, tuner, VBI, and debug data layouts. Many structures are packed and mirror binary data exchanged with device firmware.

## Important APIs/data structures
- Hardware, interface, and bus descriptors: `tmComResHWDescr`, `tmComResInterfaceDescr`, `tmComResBusDescr`.
- Command transport: `tmComResBusInfo`, `tmComResInfo`, `tmComResCmd`, and `struct cmd`.
- Descriptor headers cover external devices, GPIO, paths, antenna/tuner terminals, DMA terminals, TS format, selector, processing, encoder, audio feature, PS format, and VBI format.
- Buffer and stream structures include `tmBuffer`, `tmHWStreamParameters`, and `tmStreamParameters`.
- Encoder controls include bitrate, aspect ratio, GOP structure, audio defaults, audio bitrate, tuner standard, probe/commit, debug level/data, and firmware load info.

## Control flow
There is no executable flow. The structures are consumed by descriptor reads, command bus messages, buffer configuration, firmware API calls, and media registration code. Packed annotations preserve firmware ABI layout where required.

## Dependencies
The header depends on fixed-width kernel integer types and synchronization primitives through `saa7164.h`. It is tightly coupled to the SAA7164 firmware protocol and to register/control constants from `saa7164-reg.h`.

## Integration points
`saa7164-core.c` copies hardware/interface/bus descriptors from MMIO into `saa7164_dev` fields and validates sizes. Buffer helpers and feature files fill `tmHWStreamParameters` before programming DMA ports. API helpers use command and descriptor structures to enumerate units, configure DIF, encoder, VBI format, GPIO, audio, and debug collection.

## Risks
Alignment comments explicitly note uncertainty around `tmComResInterfaceDescr`; manual padding may be compiler- or ABI-sensitive. Typo-like fields such as `subtyle` in `tmComResDMATermDescrHeader` are ABI names in practice and risky to rename. Any structure size or packing change can corrupt firmware communication. Several structures mix virtual pointers, physical addresses, and firmware-visible fields, so misuse across CPU/device address domains is a risk.

## Test/build signals
Compile-time signal comes from structure field users across the SAA7164 driver. Runtime confidence comes from descriptor size checks in core, successful subdevice enumeration, DMA buffer programming, and firmware API command success. Failures often appear as "Structure ... is mangled", missing `BARLocation`, invalid unit IDs, or streaming configuration errors.

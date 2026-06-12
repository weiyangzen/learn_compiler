# Research: sources/linux/include/linux/iio/machine.h

## Purpose
Defines board-level IIO channel mapping records used to connect provider channel names to consumer device/channel names.

## Important APIs/Data Structures
`struct iio_map` contains provider channel, consumer device name, consumer channel, and opaque consumer data. `IIO_MAP()` is a compact initializer macro.

Structures: `struct iio_map`.
Representative macros/constants: `__LINUX_IIO_MACHINE_H__`, `IIO_MAP`.

## Control Flow
Board or machine data registers mappings; consumers later resolve named IIO channels through the IIO map table.

## Dependencies
- No direct `#include` dependencies beyond the enclosing kernel include context are present in this header.

## Integration Points
Supports non-firmware or legacy board descriptions for IIO provider/consumer relationships.

## Risks
String names are the contract. Typos or stale device names break lookup at runtime, and `consumer_data` is untyped.

## Test/Build Signals
This report was produced from header-level inspection only. Build signals to watch are compile coverage for all including drivers, configuration combinations that select the conditional stubs, section/lifetime warnings for init-only annotations where present, and ABI-facing changes to exported names, struct layouts, sysfs attributes, netlink fields, or input/IIO event codes. For IIO headers, useful runtime signals are sysfs attribute formatting, scan layout correctness, trigger completion, and buffer/event delivery on affected drivers.

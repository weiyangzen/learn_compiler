# Research: sources/linux/drivers/comedi/drivers/comedi_bond.c

## Purpose
`comedi_bond.c` is a virtual Comedi driver that merges DIO subdevices from multiple existing Comedi devices into one larger logical DIO subdevice. It does not drive hardware directly; instead it opens other Comedi minors and forwards bitfield/configuration operations.

## Important APIs/data structures
- `struct bonded_device`: stores the opened source `comedi_device`, its minor number, source subdevice index, and channel count.
- `struct comedi_bond_private`: owns the assembled bonded-device list, user-visible synthetic name, and total channel count.
- Forwarding operations: `bonding_dio_insn_bits()` and `bonding_dio_insn_config()`.
- Configuration helper: `do_dev_config()`.
- Lifecycle hooks: `bonding_attach()` and `bonding_detach()`.

## Control flow
- `bonding_attach()` allocates private state, calls `do_dev_config()` to parse configured minors and discover all DIO subdevices in those devices, then allocates one synthetic DIO subdevice whose channel count is the concatenated total.
- `do_dev_config()` validates minors, prevents self-bonding and duplicates, opens `/dev/comediN` handles with `comedi_open_from()`, scans each device for DIO subdevices with `comedi_find_subdevice_by_type()`, records their channel counts, and appends them to a dynamically grown array.
- `bonding_dio_insn_bits()` maps a logical bitfield operation onto one or more source devices by slicing the request across channel ranges and calling `comedi_dio_bitfield2()` per contributing subdevice.
- `bonding_dio_insn_config()` finds the underlying device/channel for the requested logical channel and forwards direction or query operations using `comedi_dio_config()` / `comedi_dio_get_config()`.
- `bonding_detach()` walks the recorded device list in reverse, closes each source device at most once with `comedi_close_from()`, and frees the dynamically allocated structures.

## Dependencies
- Comedi kernel-user bridge helpers from `linux/comedi.h` and `linux/comedi/comedilib.h`.
- Core Comedi subdevice APIs and DIO helpers.
- Dynamic memory helpers for resizing the list of bonded devices.

## Integration points
- This driver sits above other Comedi devices rather than below the hardware bus layer.
- It depends on source devices already being present and openable by minor number.
- The generated `dev->board_name` is a synthetic string of `minor:subdev` pairs, which becomes the user-facing identity for the bonded device.

## Risks
- Only DIO subdevices are supported; AI/AO/command support is intentionally absent.
- Bonding depends on live minor numbers and successful `comedi_open_from()` calls, so system configuration drift can break attachment.
- Partial failures during configuration can leave the attach path relying on dynamic cleanup behavior; reviewers should pay attention to error-path resource release.
- Channel mapping logic spans devices and bit ranges, so off-by-one mistakes would surface as wrong logical-to-physical channel routing.

## Test/build signals
- Source metadata marks the driver status as `works`.
- The attach path emits an informational summary including total channels and source device count, which is a strong runtime sanity signal.
- There are no explicit tests in the file; effective validation would require multiple Comedi devices with DIO subdevices and cross-device bitfield exercises.

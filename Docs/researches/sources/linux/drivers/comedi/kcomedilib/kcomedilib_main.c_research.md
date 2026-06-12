# Research: sources/linux/drivers/comedi/kcomedilib/kcomedilib_main.c

## Purpose
This file implements the kernel-side Comedi helper library. It lets kernel code open another Comedi device safely, prevents circular “device opens device” graphs, and exposes small DIO-oriented helper APIs built on top of Comedi instructions.

## Important APIs/data structures
- `kcomedilib_to_from[COMEDI_NUM_BOARD_MINORS][COMEDI_NUM_BOARD_MINORS]` is the adjacency/count matrix for tracking device-to-device open relationships.
- `kcomedilib_set_link_from_to()` performs loop detection and increments the open-link count, capped at 255.
- `kcomedilib_clear_link_from_to()` decrements a tracked link on close.
- Exported APIs: `comedi_open_from()`, `comedi_close_from()`, `comedi_dio_get_config()`, `comedi_dio_config()`, `comedi_dio_bitfield2()`, `comedi_find_subdevice_by_type()`, `comedi_get_n_channels()`.
- `comedi_do_insn()` is the central private helper that locks the device, validates attachment state and subdevice/chanspec, marks the subdevice busy, and dispatches supported instructions.

## Control flow
`comedi_open_from()` parses a fake `/dev/comediN` pathname, resolves the minor to a Comedi device, takes the attach read lock, and only returns the device if it is attached and adding the “from -> to” relationship would not create a loop. DIO helpers then synthesize `struct comedi_insn` values and route them through `comedi_do_insn()`, which serializes on `dev->mutex`, validates the target subdevice, runs `comedi_check_chanlist()`, and finally dispatches to `insn_bits` or `insn_config`. `comedi_close_from()` releases the recorded graph edge and drops the Comedi device reference.

## Dependencies
- Comedi core APIs: `comedi_dev_get_from_minor()`, `comedi_dev_put()`, `comedi_check_chanlist()`, `CR_PACK()`, `CR_CHAN()`, and subdevice operation pointers.
- Kernel synchronization primitives: mutexes, rwsems, and bitmap helpers.
- Device model fields from `struct comedi_device` and `struct comedi_subdevice`.

## Integration points
- Exports GPL symbols intended for other kernel modules that need to drive Comedi devices programmatically.
- Integrates tightly with Comedi attachment locking and reference counting.
- Treats `/dev/comediN` strings as the stable external identifier for cross-device opens.

## Risks
- The loop-prevention logic assumes the adjacency matrix never already contains a cycle; corruption there would undermine the termination argument in `kcomedilib_set_link_from_to()`.
- `comedi_do_insn()` supports only a narrow subset of instruction types here, so callers expecting generic Comedi instruction coverage will get `-EINVAL`.
- The API depends on callers passing the same `from` identifier to `comedi_close_from()` that they used for `comedi_open_from()`, but the file does not enforce that relationship beyond decrementing the matrix.

## Test/build signals
- Build signals: the file exports multiple GPL symbols and is the sole object in `kcomedilib`.
- Runtime positive signals: successful opens return a referenced attached `struct comedi_device *`; helper functions return normal Comedi instruction counts.
- Runtime failure signals: invalid paths, invalid minors, attach-state checks, bad chanspecs, busy subdevices, and loop detection all return `NULL` or negative errno values.

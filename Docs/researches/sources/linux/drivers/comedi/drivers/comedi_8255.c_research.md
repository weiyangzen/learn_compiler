# Research: sources/linux/drivers/comedi/drivers/comedi_8255.c

## Purpose
`comedi_8255.c` is the generic Comedi support layer for Intel 8255-compatible digital I/O chips. It turns an 8255 into a single 24-channel DIO subdevice with block-granularity direction control and hides bus-specific access behind reusable initialization helpers.

## Important APIs/data structures
- `struct subdev_8255_private`: stores the register-base context and the active I/O callback.
- Internal DIO handlers: `subdev_8255_insn()` and `subdev_8255_insn_config()`.
- Configuration helper: `subdev_8255_do_config()`.
- Public constructors: `subdev_8255_io_init()`, `subdev_8255_mm_init()`, `subdev_8255_cb_init()`.
- Accessor: `subdev_8255_regbase()`.

## Control flow
- Each public init function funnels into `__subdev_8255_init()`, which allocates private state, stores the chosen PIO/MMIO/callback accessor, fills out standard DIO subdevice fields, and programs the initial 8255 mode.
- `subdev_8255_insn()` updates cached state using `comedi_dio_update_state()`, writes affected ports A/B/C selectively, then reads back all three ports and returns the composite 24-bit value.
- `subdev_8255_insn_config()` maps a channel number to one of the four 8255 direction groups, delegates the mask handling to `comedi_dio_insn_config()`, and reprograms the control word with `subdev_8255_do_config()`.
- `subdev_8255_do_config()` converts Comedi `io_bits` into the 8255 mode-0 control word, where cleared bits indicate outputs and set bits indicate inputs.

## Dependencies
- Core Comedi DIO helpers and range tables.
- `linux/comedi/comedi_8255.h` for port constants and control-word bit definitions.
- Linux port I/O or MMIO accessors depending on the chosen init path.

## Integration points
- This module is a foundational utility reused by many board drivers in this directory, including PCI, MMIO-mapped, and callback-mapped devices.
- The callback-based initializer allows drivers with nonstandard register spacing or transport semantics to reuse the same DIO behavior without copying logic.
- `subdev_8255_regbase()` gives integrating drivers a way to recover the stored context later if needed.

## Risks
- Direction is only configurable in 8255 hardware groups, not per bit; callers expecting per-channel direction must understand that limitation.
- The module only supports 8255 mode 0, so boards needing handshaking or more advanced modes must bypass it.
- Correct behavior depends on the caller choosing the proper mapping function and context; the generic layer does not validate board-specific register layout beyond a non-null callback.

## Test/build signals
- Source metadata marks the module status as `works`.
- Public entry points are exported with `EXPORT_SYMBOL_GPL`, so downstream driver linkage is an immediate build-time signal.
- Runtime correctness is easy to observe through readback across ports A/B/C and through direction changes, but the file itself contains no standalone tests.

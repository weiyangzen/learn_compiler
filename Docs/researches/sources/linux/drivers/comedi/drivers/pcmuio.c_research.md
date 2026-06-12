# Research: sources/linux/drivers/comedi/drivers/pcmuio.c

## Purpose
This file implements the Comedi low-level driver for Winsystems PCM-UIO48A and PCM-UIO96A digital I/O boards. It exposes 24-channel DIO subdevices per ASIC half, supports per-line direction control, and optionally exposes edge-detection interrupt acquisition on the first 24 channels of each ASIC.

## Important APIs/Data Structures
- `struct pcmuio_board` maps board names to ASIC count, which determines I/O size and subdevice layout.
- `struct pcmuio_asic` tracks interrupt state with `enabled_mask`, `active`, and two spinlocks: one for page-register serialization and one for runtime interrupt state.
- `struct pcmuio_private` stores the per-device ASIC array and optional second IRQ line.
- `pcmuio_write()` and `pcmuio_read()` are the core register access helpers. They abstract the paged WS16C48 register model and are used by both DIO and interrupt paths.
- `pcmuio_dio_insn_bits()` and `pcmuio_dio_insn_config()` are the Comedi instruction handlers for state updates and per-channel direction changes.
- `pcmuio_cmd()`, `pcmuio_cmdtest()`, `pcmuio_cancel()`, and `pcmuio_inttrig_start_intr()` implement the async command interface for interrupt-driven acquisitions.

## Control Flow
- `pcmuio_attach()` validates the ISA I/O region, allocates private state, optionally requests one or two IRQs, allocates subdevices, and upgrades subdevices `0` and `2` to command-capable interrupt readers when IRQs are present.
- DIO writes flow through `comedi_dio_update_state()` into `pcmuio_dio_insn_bits()`, which inverts output semantics before programming the ASIC because logic low drives the output and logic high leaves the pin high-impedance.
- Interrupt acquisitions begin in `pcmuio_cmd()`. For `TRIG_NOW`, `pcmuio_start_intr()` immediately programs polarity and enable masks; for `TRIG_INT`, it installs `pcmuio_inttrig_start_intr()` first.
- Hardware IRQs enter `pcmuio_interrupt()`, which dispatches by IRQ line to `pcmuio_handle_asic_interrupt()`. That reads the interrupt ID page, clears it, and passes the triggered bitmask to `pcmuio_handle_intr_subdev()`.
- `pcmuio_handle_intr_subdev()` remaps raw channel bits into chanlist-relative sample bits, writes one sample to the Comedi buffer, and raises `COMEDI_CB_EOA` when `TRIG_COUNT` is satisfied.
- `pcmuio_detach()` resets ASIC state and frees a second IRQ if it was separately requested.

## Dependencies
- Depends on the Comedi core API in `linux/comedi/comedidev.h` for subdevice allocation, trigger validation, async buffering, and legacy attach/detach support.
- Depends on kernel interrupt and port-I/O facilities from `linux/interrupt.h` and `outb()/inb()`.
- Assumes the board is jumper-configured and non-discoverable; configuration comes from Comedi config options rather than bus enumeration.

## Integration Points
- Registers as `module_comedi_driver(pcmuio_driver)`, so Comedi’s legacy attach path is the entry point.
- Maps board names from `pcmuio_boards[]` through the driver’s `board_name`, `offset`, and `num_names` fields.
- Uses Comedi async command semantics with `TRIG_NOW`, `TRIG_INT`, `TRIG_EXT`, `TRIG_COUNT`, and `TRIG_NONE`.
- Integrates with user space as DIO subdevices plus optional packed `lsampl` interrupt-reading subdevices.

## Risks
- The file comment explicitly says IRQ support was added but untested; the command path should be treated as higher risk than the basic DIO path.
- `dev->read_subdev` is overwritten during subdevice setup even though the interrupt handler for this driver mostly avoids relying on it. That is safe locally because `pcmuio_handle_asic_interrupt()` indexes subdevices directly, but it is easy to misread.
- Output semantics are inverted and input mode is implemented by writing zeros to force high-impedance. Future edits that assume normal push-pull logic are likely to break behavior.
- The two-IRQ arrangement for the 96-channel board can share or split IRQ lines, which increases attach and teardown edge cases.

## Test/Build Signals
- The file advertises status `works` for core functionality and documents board configuration options in comments.
- No dedicated unit tests or self-tests are present in the listed files for this driver.
- Build integration is via Comedi module registration only; successful compilation depends on standard Comedi and kernel ISA I/O infrastructure.

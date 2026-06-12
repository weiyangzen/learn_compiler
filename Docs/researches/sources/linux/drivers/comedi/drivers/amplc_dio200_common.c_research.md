# Research: sources/linux/drivers/comedi/drivers/amplc_dio200_common.c

## Purpose
- Implements the shared operational core for Amplicon DIO200 ISA and PCI/PCIe boards.
- Abstracts register access, interrupt-subdevice behavior, 8254 counter configuration, 8255 digital-I/O configuration, and PCIe timestamp timer support.
- Builds concrete Comedi subdevices from the board descriptor supplied by the front-end driver.

## Important APIs and Data Structures
- `struct dio200_subdev_intr`: per-interrupt-subdevice state for valid sources, enabled sources, and active-command state.
- `struct dio200_subdev_8255`: tracks the register offset of one 8255 instance.
- `dio200_read8()/write8()/read32()/write32()`: unify I/O-port vs MMIO access and apply PCIe register shifting.
- `dio200_subdev_intr_*()` functions: implement the command-capable interrupt subdevice.
- `dio200_subdev_8254_*()` functions: expose counter clock/gate routing and initialize counter subdevices.
- `dio200_subdev_8255_*()` functions: implement direction control and bit I/O for 24-channel 8255 subdevices.
- `dio200_subdev_timer_*()` functions: expose the PCIe free-running timestamp timer.
- `amplc_dio200_common_attach()`: the exported builder that walks the board descriptor and requests IRQs.

## Control Flow
- Front-end attach code calls `amplc_dio200_common_attach()` after setting `dev->board_ptr` and any I/O/MMIO mapping.
- The helper allocates `board->n_subdevs` and iterates each `sdtype`, dispatching to 8254 init, 8255 init, interrupt-subdevice init, timer-subdevice setup, or marking a slot unused.
- For interrupt-capable boards, `dio200_subdev_intr_cmdtest()` constrains the command API to `TRIG_NOW/TRIG_INT` start, `TRIG_EXT` scan begin, packed bit samples, and count-or-none stop.
- `dio200_subdev_intr_cmd()` either enables sources immediately or defers enable until an internal trigger; `dio200_interrupt()` routes hardware IRQs to `dio200_handle_read_intr()`.
- The interrupt handler temporarily disables triggered sources, reads/clears pending status, repacks only requested channel bits into one sample, and re-enables the sources quickly.
- 8254 configuration optionally exposes hardware-specific gate/clock routing through `INSN_CONFIG_SET_*` and `GET_*`.
- PCIe boards additionally surface a `COMEDI_SUBD_TIMER` that reads and configures the timestamp counter.

## Dependencies
- Depends on `amplc_dio200.h` for the board descriptor contract.
- Uses Comedi 8254 and 8255 helpers extensively.
- Uses generic kernel IRQ and MMIO/port-I/O primitives.

## Integration Points
- Shared by both `amplc_dio200.c` and `amplc_dio200_pci.c`; both front-ends rely on its exported symbols.
- The `is_pcie` board flag changes register addressing by shifting offsets and unlocks the timestamp timer path.
- Only one interrupt subdevice becomes `dev->read_subdev`; additional interrupt descriptor slots are left unused if an IRQ subdevice is already assigned.

## Risks
- Behavior is highly descriptor-driven; a wrong `sdtype`/`sdinfo` entry can instantiate a structurally valid but semantically wrong device.
- PC214E-style boards without an interrupt status register rely on a single-source special case, so their async path is much simpler and easier to mis-assume.
- The access abstraction must keep I/O-port and MMIO offset math aligned, especially for PCIe boards where registers are sparse in address space.
- Interrupt source masking and reenabling are carefully sequenced; race conditions would be subtle if this code is modified.

## Test/Build Signals
- Exports `amplc_dio200_common_attach()` and `amplc_dio200_set_enhance()` with `EXPORT_SYMBOL_GPL`.
- The file reports itself as the shared helper for the ISA and PCI drivers and builds as a normal kernel object rather than a standalone Comedi driver.
- Successful build requires Comedi 8254/8255 support and whichever access model the target board uses.

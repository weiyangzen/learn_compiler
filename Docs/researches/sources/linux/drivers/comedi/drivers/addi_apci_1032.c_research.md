# Research: sources/linux/drivers/comedi/drivers/addi_apci_1032.c

## Purpose
This driver supports the ADDI-DATA APCI-1032 digital input board. It models the hardware as a 32-channel DI subdevice plus an optional asynchronous change-of-state interrupt subdevice when IRQ setup succeeds.

## Important APIs/Data Structures
- `struct apci1032_private`: stores AMCC I/O base plus change-of-state mode registers and control bits.
- `apci1032_reset()`: disables interrupts and clears mode/status state.
- COS path: `apci1032_cos_insn_config()`, `apci1032_cos_insn_bits()`, `apci1032_cos_cmdtest()`, `apci1032_cos_cmd()`, `apci1032_cos_cancel()`, `apci1032_interrupt()`.
- Basic DI path: `apci1032_di_insn_bits()`.
- PCI lifecycle: `apci1032_auto_attach()`, `apci1032_detach()`, PCI ID table.

## Control Flow
Auto-attach allocates private state, enables PCI resources, records the AMCC bridge BAR and board I/O BAR, resets hardware, then optionally requests a shared IRQ. It allocates two subdevices: a normal 32-bit DI reader and, if IRQs are available, a one-channel async DI subdevice representing change-of-state events. Userspace must first configure COS behavior with `INSN_CONFIG_DIGITAL_TRIG`, which populates `mode1`, `mode2`, and `ctrl` for either OR/edge or AND/level logic. Starting an async command via `apci1032_cos_cmd()` writes those cached settings into hardware and enables IRQ delivery.

On interrupt, the handler first checks the AMCC bridge interrupt status, verifies APCI-1032 interrupt enable state, disables board IRQ generation, latches the board status register into `s->state`, pushes one sample into the Comedi buffer, calls `comedi_handle_events()`, and then reenables the board interrupt. Cancel or detach paths reset the board and rely on `comedi_pci_detach()` for generic PCI cleanup.

## Dependencies
- Comedi PCI helper layer and async command framework.
- AMCC S5933 bridge definitions from `amcc_s5933.h`.
- Linux IRQ APIs.

## Integration Points
The driver integrates with Comedi async read commands for change-of-state events and with the shared Comedi PCI probe/remove wrappers. It depends on `dev->read_subdev` to route interrupts into the COS subdevice buffer.

## Risks
- Only channels 0-15 participate in COS logic even though the main DI subdevice exposes 32 channels.
- The interrupt handler trusts AMCC interrupt assertion plus board enable bits; spurious or sticky bridge conditions could still reach it.
- COS behavior is configuration-sensitive: starting a command without prior trigger configuration returns `-EINVAL`.
- Without a working IRQ, the second subdevice is marked unused and async event support disappears entirely.

## Test/Build Signals
- A successful probe should create one DI subdevice and, when IRQ allocation works, one async COS subdevice.
- The command-test function enforces a narrow trigger contract (`TRIG_NOW`, `TRIG_EXT`, `TRIG_FOLLOW`, `TRIG_COUNT`, `TRIG_NONE`), which is a useful runtime validation signal.
- The exported board metadata and PCI table show this is a single-board, PCI-only driver.

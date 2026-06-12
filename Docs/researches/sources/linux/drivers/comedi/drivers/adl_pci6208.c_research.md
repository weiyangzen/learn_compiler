# Research: sources/linux/drivers/comedi/drivers/adl_pci6208.c

## Purpose
This driver supports ADLink PCI-6208 and PCI-6216 multi-channel analog output cards, plus their small digital input/output blocks.

## Important APIs/Data Structures
- Register map for AO control/status and shared DIO port.
- `pci6208_ao_eoc()` and `pci6208_ao_insn_write()`: paced analog-output writes using `comedi_timeout()`.
- `pci6208_di_insn_bits()` and `pci6208_do_insn_bits()`: 4-bit digital I/O handlers.
- `pci6208_auto_attach()`: initializes AO, DI, and DO subdevices.

## Control Flow
Attach enables the PCI device, uses BAR2 as the I/O base, allocates three subdevices, and configures them as 16-channel AO, 4-channel DI, and 4-channel DO. The AO subdevice allocates readback storage and always exposes 16 channels even though PCI-6208 boards only wire the lower 8 to actual DACs. Output writes wait for the board’s data-send busy bit to clear, convert values to the hardware’s two’s-complement format with `comedi_offset_munge()`, and then write the selected channel register. The shared digital register is split into a low nibble of outputs and a high nibble of inputs; attach samples the output nibble to seed the DO software state.

## Dependencies
- Comedi PCI helper APIs.
- Generic Comedi helpers `comedi_timeout()`, `comedi_alloc_subdev_readback()`, `comedi_dio_update_state()`, and `comedi_offset_munge()`.
- Linux delay header is included, though the current code relies on Comedi timeout polling rather than explicit sleeps.

## Integration Points
This is a straightforward example of a mixed analog-output and digital-I/O Comedi PCI driver. It depends on the core readback helper to make AO channels readable through generic Comedi behavior.

## Risks
- The driver deliberately exposes nonfunctional upper AO channels on PCI-6208 hardware because the registers exist; userspace must know only 8 are physically connected there.
- Analog output timing is handled by polling a single status bit; hardware that never clears it will stall writes until timeout.
- DI and DO share a single register, so incorrect masking would cross-contaminate directions.

## Test/Build Signals
- Probe success should yield three subdevices with AO readback enabled.
- The documented shared PCI device ID plus PLX subsystem ID path provides multiple probe permutations to test.
- Analog-output timeout behavior is the main runtime correctness signal.

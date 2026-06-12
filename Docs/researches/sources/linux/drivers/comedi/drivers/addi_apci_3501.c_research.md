# Research: sources/linux/drivers/comedi/drivers/addi_apci_3501.c

## Purpose
This driver supports the ADDI-DATA APCI-3501 analog output board. It handles EEPROM-based board introspection, analog output programming, small digital I/O blocks, and exposes EEPROM contents as a readable internal memory subdevice.

## Important APIs/Data Structures
- `struct apci3501_private`: stores the AMCC BAR base and a timer-mode byte placeholder.
- AO helpers: `apci3501_wait_for_dac()`, `apci3501_ao_insn_write()`.
- EEPROM helpers: `apci3501_eeprom_wait()`, `apci3501_eeprom_readw()`, `apci3501_eeprom_get_ao_n_chan()`, `apci3501_eeprom_insn_read()`.
- DIO handlers: `apci3501_di_insn_bits()`, `apci3501_do_insn_bits()`.
- Lifecycle helpers: `apci3501_reset()`, `apci3501_auto_attach()`, `apci3501_detach()`.
- `apci3501_ao_range`: per-board AO range description.

## Control Flow
Auto-attach allocates private state, enables PCI, records the AMCC BAR and main BAR, and queries EEPROM over the AMCC NVRAM interface to determine whether the board has 4 or 8 analog output channels. It allocates five subdevices: AO if the EEPROM reports analog outputs, DI, DO, an unused timer/watchdog placeholder, and a memory subdevice that exposes 256 16-bit EEPROM words. It then resets outputs to a safe default.

Analog output writes first program the global polarity/range mode, because all AO channels share one output range selection. Each sample then waits for DAC readiness, writes a packed channel/value word, and updates software readback. The EEPROM path issues byte-oriented commands through AMCC mailbox/NVRAM registers, reconstructs 16-bit words, and uses that both for board introspection and for the user-visible internal EEPROM subdevice.

## Dependencies
- Comedi PCI helper APIs and readback helper allocation.
- AMCC S5933 bridge register definitions for EEPROM access.

## Integration Points
This driver integrates normal Comedi AO/DI/DO subdevices with an internal `COMEDI_SUBD_MEMORY` subdevice, which is less common. It also shows a pure EEPROM-driven capability discovery path rather than relying solely on PCI IDs.

## Risks
- The comments note that timer/watchdog support is not currently implemented, leaving a permanently unused subdevice slot.
- Analog output range is global across channels; per-channel mixed-range use is impossible and the driver enforces that hardware model.
- EEPROM parsing is critical for determining channel count; a bad read would mis-size the AO subdevice.
- `apci3501_wait_for_dac()` busy-waits without a Comedi timeout wrapper, so a stuck DAC-ready bit could hang longer than simpler drivers.

## Test/Build Signals
- Successful probe should reveal either a 4-channel or 8-channel AO subdevice based on EEPROM contents.
- The EEPROM memory subdevice is a direct runtime verification surface for the NVRAM access path.
- Correct AO readback allocation and safe reset to 0 V are the main attach-time signals.

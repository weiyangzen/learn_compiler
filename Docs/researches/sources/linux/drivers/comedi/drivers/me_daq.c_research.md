# Research: sources/linux/drivers/comedi/drivers/me_daq.c

## Purpose
This file implements a Comedi PCI driver for Meilhaus ME-2600i and ME-2000i boards. It supports immediate analog input, analog output on boards that have DACs, and 32-bit digital I/O, with optional firmware download for the ME-2600i.

## Important APIs/data structures
- `struct me_board` distinguishes board models by firmware need and AO presence.
- `struct me_private_data` caches PLX register base and mirrors of control/DAC-control registers.
- `me_ai_insn_read()` programs the channel-list FIFO and performs immediate ADC conversions.
- `me_ao_insn_write()` enables DACs, programs range/gain bits, writes AO data, and triggers update.
- `me2600_xilinx_download()` loads the external firmware blob into the board’s Xilinx device.
- `me_dio_insn_config()` and `me_dio_insn_bits()` manage two 16-bit DIO banks.

## Control flow
`me_auto_attach()` selects the board descriptor, enables the PCI function, remaps the PLX and board MMIO bars, optionally downloads firmware for ME-2600i boards, resets the card, and allocates three subdevices.

AI reads clear the channel-list and ADC FIFOs, re-enable them, write one chanlist entry into `ME_AI_FIFO_REG`, set software-trigger mode in the mirrored `ctrl1`, start conversion by reading `ME_CTRL1_REG`, poll `me_ai_eoc()` until the ADC FIFO is non-empty, and then read/munge the sample from the FIFO. AO writes enable DAC and buffered-DAC mode, update per-channel DAC control bits for gain and polarity, write one or more data values, and finally trigger DAC update by reading `ME_CTRL2_REG`. DIO configuration toggles enable bits for two 16-bit ports based on Comedi `io_bits`.

## Dependencies
- Linux PCI/MMIO support plus `schedule_timeout_interruptible()` for firmware loader delays.
- Comedi PCI helpers and immediate-mode insn helpers.
- `plx9052.h` for PLX bridge register definitions.
- External firmware `me2600_firmware.bin` for firmware-requiring boards.

## Integration points
- Registered via `module_comedi_pci_driver()`.
- Exposes `AI`, optional `AO`, and `DIO` subdevices.
- Uses `comedi_load_firmware()` and Comedi readback allocation for AO.

## Risks
- Header status is `experimental`.
- Firmware loading uses coarse one-second sleeps, so attach latency is high and timeout behavior is blunt.
- AI supports differential mode only on channels 0-7 and only with bipolar ranges; misuse returns `-EINVAL`.
- The file includes interrupt definitions but does not expose an async/IRQ-driven acquisition path here, so capability is intentionally limited.

## Test/build signals
- The driver declares a small PCI table and `MODULE_FIRMWARE(ME2600_FIRMWARE)`.
- Attach-time checks cover firmware download, MMIO remap success, and subdevice allocation.
- There are no self-tests; meaningful validation would need both firmware-bearing and firmware-free boards.

# Research: sources/linux/drivers/media/usb/pvrusb2/pvrusb2-fx2-cmd.h

## Purpose
Defines numeric FX2 firmware command opcodes used by PVRUSB2 hardware, encoder, I2C, firmware, power, IR, and digital-TV control paths.

## Important APIs/Data Structures
- Memory access opcodes: `FX2CMD_MEM_WRITE_DWORD`, `FX2CMD_MEM_READ_DWORD`, and `FX2CMD_MEM_READ_64BYTES`.
- Register/I2C opcodes: `FX2CMD_REG_WRITE`, `FX2CMD_REG_READ`, `FX2CMD_I2C_WRITE`, and `FX2CMD_I2C_READ`.
- Streaming/power opcodes include analog and DTV streaming on/off, power on/off, deep reset, EEPROM address, IR code, and model-specific demod/sleep pins.

## Control Flow
No executable flow. Other modules place these constants into FX2 command buffers passed to `pvr2_send_request()` or equivalent hardware helpers.

## Dependencies
Standalone header with no external includes.

## Integration Points
Used by encoder mailbox access, hardware initialization/reset, I2C transport, IR handling, digital stream control, and firmware post-processing paths.

## Risks
These values are firmware ABI constants; any change breaks communication with device firmware. Some commands are model-specific, so callers must gate them by device descriptor.

## Test/Build Signals
Runtime validation is indirect: successful register/memory/I2C/streaming operations confirm opcode correctness. Build validation is simply header inclusion and constant use.

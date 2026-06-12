# Research: sources/linux/drivers/media/usb/dvb-usb/dibusb.h

## Purpose
This header centralizes definitions for DiBUSB-based receiver drivers. It declares the firmware bulk protocol request IDs, common state structures, exported helper prototypes, default remote interval, and required demod/tuner includes.

## Important APIs/Data Structures
- Protocol macros define DiBUSB requests such as `DIBUSB_REQ_I2C_READ`, `DIBUSB_REQ_I2C_WRITE`, `DIBUSB_REQ_POLL_REMOTE`, `DIBUSB_REQ_SET_STREAMING_MODE`, and `DIBUSB_REQ_SET_IOCTL`.
- IOCTL macros define firmware power and stream commands, including `DIBUSB_IOCTL_CMD_POWER_MODE`, `DIBUSB_IOCTL_POWER_WAKEUP`, and stream enable/disable commands.
- `struct dibusb_state` stores `struct dib_fe_xfer_ops ops`, `mt2060_present`, and `tuner_addr`.
- `struct dibusb_device_state` stores RC5 repeat/toggle bookkeeping, though it is not used by every path in this subset.
- Extern declarations expose common I2C, frontend/tuner attach, power, streaming, PID, EEPROM, keymap, and RC query helpers.

## Control Flow
The header has no runtime flow. Its macros and structures are used by DiBUSB MB/MC drivers to construct control messages and by common helpers to translate framework callbacks into DiBUSB firmware requests.

## Dependencies
It includes `dvb-usb.h`, `dib3000.h`, `dib3000mc.h`, and `mt2060.h`. Consumers must link against the DiBUSB common objects and the relevant frontend/tuner modules for the declared attach helpers to resolve.

## Integration Points
`dibusb-common.c`, `dibusb-mb.c`, `dibusb-mc-common.c`, and `dibusb-mc.c` include this header. It forms the contract between board property files and common DiBUSB protocol helpers. The request constants also encode the USB bulk command protocol used by the firmware on endpoint `0x01`.

## Risks
Protocol constants are firmware ABI values, not local implementation details. Changing them breaks I2C, streaming, remote polling, or power control. `MAX_XFER_SIZE` appears both here and in `dibusb-common.c`; inconsistent changes can confuse transfer bounds. Any change to `struct dibusb_state` affects per-adapter private allocation sizes in property tables.

## Test/Build Signals
Compile success across all DiBUSB objects is the primary build signal. Runtime validation should exercise I2C read/write, EEPROM reads, power transitions, stream enable/disable, PID filtering, and remote polling because each uses request constants from this header.

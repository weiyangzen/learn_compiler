# Research: sources/linux/include/uapi/linux/comedi.h

## Purpose
This header defines the COMEDI userspace ABI for control and measurement devices, including device configuration, subdevice/channel metadata, synchronous instructions, asynchronous acquisition commands, buffer management, range descriptions, and hardware-specific routing constants.

## Important APIs/Data Structures
Important macros pack and unpack channel specs: `CR_PACK`, `CR_PACK_FLAGS`, `CR_CHAN`, `CR_RANGE`, and `CR_AREF`. Core ioctls include `COMEDI_DEVCONFIG`, `COMEDI_DEVINFO`, `COMEDI_SUBDINFO`, `COMEDI_CHANINFO`, `COMEDI_RANGEINFO`, `COMEDI_CMD`, `COMEDI_CMDTEST`, `COMEDI_INSNLIST`, `COMEDI_INSN`, `COMEDI_BUFCONFIG`, and `COMEDI_BUFINFO`. Core structures include `struct comedi_insn`, `struct comedi_insnlist`, `struct comedi_cmd`, `struct comedi_chaninfo`, `struct comedi_rangeinfo`, `struct comedi_krange`, `struct comedi_subdinfo`, `struct comedi_devinfo`, `struct comedi_devconfig`, `struct comedi_bufconfig`, and `struct comedi_bufinfo`.

## Control Flow
Userspace discovers device and subdevice metadata, optionally configures legacy devices, sends synchronous instructions or instruction lists, validates asynchronous commands with `COMEDI_CMDTEST`, starts acquisition or output with `COMEDI_CMD`, and manages buffer positions with `COMEDI_BUFINFO`.

## Dependencies
The header depends on ioctl encoding macros and `__user` pointer annotations from the UAPI environment. It otherwise carries a large self-contained set of trigger, subdevice, range, counter, PWM, 8254, National Instruments, Amplicon, and Kolter constants.

## Integration Points
It integrates COMEDI character devices, comedilib, analog/digital I/O applications, data acquisition drivers, counter/timer hardware, and board-specific routing logic.

## Risks
Risk is high because this is a broad binary ABI with userspace pointers, variable arrays, legacy aliases, and hardware-specific enums. Packed chanspec flags share bit fields, `COMEDI_CMD` can be modified by the driver, and many routing constants encode hardware register meanings.

## Test/Build Signals
Build signals include userspace libraries compiling with all ioctl payloads. Runtime signals include correct device/subdevice discovery, successful instruction execution, `COMEDI_CMDTEST` normalization, acquisition buffer movement, and board-specific route validation.

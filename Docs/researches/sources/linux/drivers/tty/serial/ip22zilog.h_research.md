# Research: sources/linux/drivers/tty/serial/ip22zilog.h

## Purpose
This header defines the SGI IP22 Zilog Z8530 register layout and bit vocabulary used by `ip22zilog.c`. It abstracts the channel MMIO layout, baud-rate generator conversion, register numbers, command bits, control bits, status bits, and small helper macros.

## Important APIs and Data Structures
`struct zilog_channel` models one Zilog channel with endian-dependent spacing for `control` and `data` registers. `struct zilog_layout` places channel B before channel A, matching the hardware layout used by probe. `NUM_ZSREGS` fixes the cached register array size in the C driver. `BRG_TO_BPS()` and `BPS_TO_BRG()` convert between baud-rate generator constants and bit rates.

## Control Flow
The header contains no executable driver control flow, but it drives the C file's register programming sequence. Register constants `R0` through `R15` select Zilog write/read registers; command macros such as `RES_EXT_INT`, `RES_Tx_P`, `ERR_RES`, and `FHWRES` are written through R0/R9 paths; control masks such as `RxENAB`, `TxENAB`, `PAR_ENAB`, `X16CLK`, `BRENAB`, `DCDIE`, `CTSIE`, and `BRKIE` populate cached write registers; status masks such as `Rx_CH_AV`, `Tx_BUF_EMP`, `DCD`, `CTS`, `PAR_ERR`, `Rx_OVR`, `CRC_ERR`, and interrupt-pending bits steer interrupt handling.

## Dependencies
The header depends on `<asm/byteorder.h>` to define the MMIO byte layout correctly. It is otherwise a hardware definition file consumed by `ip22zilog.c` and MMIO accessor code.

## Integration Points
`ip22zilog.c` uses this header for channel offsets with `offsetof(struct zilog_layout, channelA/channelB)`, for cached register indexes, for baud conversion in termios setup, and for interrupt and error decoding. The helper macros `ZS_CLEARERR`, `ZS_CLEARSTAT`, and `ZS_CLEARFIFO` provide direct command sequences for clearing chip state.

## Risks
The endian-dependent `struct zilog_channel` layout must match the bus wiring; an incorrect layout would swap or misalign control/data access. Register bit names are reused across read and write registers, so call sites must use them in the correct context. Baud conversion depends on the caller passing the correct divided clock. The helper macros perform raw reads/writes with delays and assume the caller has already satisfied locking and ordering requirements.

## Test and Build Signals
Build signals are successful compilation of `ip22zilog.c` with this header on the IP22 target. Runtime validation is indirect: correct port probing offsets, sensible baud programming, RX/TX interrupt decoding, modem status updates, and reliable clear-error/clear-status behavior on real Zilog hardware.

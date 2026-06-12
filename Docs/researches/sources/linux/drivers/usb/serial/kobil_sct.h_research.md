# Research: sources/linux/drivers/usb/serial/kobil_sct.h

## Purpose
This header defines KOBIL smart-card terminal vendor request ids and bit masks used by `kobil_sct.c`. It covers baud/parity/stop-bit encoding, status-line control, queue purge/reset operations, status-line reads, and firmware/hardware version queries.

## Important APIs/Data Structures
- `SUSBCRequest_SetBaudRateParityAndStopBits` plus `SUSBCR_SBR_*`, `SUSBCR_SPASB_*`, and stop-bit masks encode line settings.
- `SUSBCRequest_SetStatusLinesOrQueues` plus `SUSBCR_SSL_*` define RTS/DTR changes and TX/RX purge operations.
- `SUSBCRequest_GetStatusLineState` plus `SUSBCR_GSL_*` define status bits such as RX char, TX empty, CTS/DSR changes, break, errors, and ring.
- `SUSBCRequest_Misc`, `SUSBCR_MSC_ResetReader`, and `SUSBCR_MSC_ResetAllQueues` define miscellaneous reset operations.
- `SUSBCRequest_GetMisc`, `SUSBCR_MSC_GetFWVersion`, and `SUSBCR_MSC_GetHWVersion` define version reads.

## Control Flow
`kobil_sct.c` builds vendor control-message values by OR-ing the macros from this header. Open uses GetMisc requests to retrieve versions and may set 9600/even/1-stop plus reset queues. Termios updates construct a new baud/parity/stop value. `tiocmset` sends SET/CLR RTS/DTR masks. `TCFLSH` sends `SUSBCR_MSC_ResetAllQueues`, and `tiocmget` checks `SUSBCR_GSL_DSR`.

## Dependencies
This header is standalone and supplies numeric constants only. It depends on the KOBIL firmware protocol and on the driver wrapping these values in USB vendor control requests.

## Integration Points
The sole consumer in this subset is `kobil_sct.c`. The macros form the boundary between Linux tty concepts and KOBIL control transfer values.

## Risks
- Bit masks are combined into a single `u16` control value; invalid combinations may be accepted by the compiler but rejected or misinterpreted by devices.
- Several status bits are defined but not fully consumed by the driver, so adding behavior requires knowing whether bits are latched, edge-triggered, or current state.
- The request names distinguish status-line changes and queue purges under the same request id, which can lead to accidental misuse.

## Test/Build Signals
Build validation is that `kobil_sct.c` compiles and references these macros. Runtime signals include successful hardware/firmware version reads, line-setting control transfers for 1200/9600 with parity and stop bits, queue reset on flush, DSR reads, and RTS/DTR set/clear requests on products that support them.

# Research: sources/linux/drivers/mmc/host/mvsdio.h

## Purpose

This header defines the Marvell Orion SDIO/MMC controller register map and bit fields used by `mvsdio.c`. It is a hardware-description header rather than an implementation file, covering command formatting, transfer mode control, host control, clock/reset, normal and error interrupts, AutoCMD12, FIFO, DMA address, and MBUS window registers.

## Important APIs/Data Structures

- Clock constants `MVSD_CLOCKRATE_MAX` and `MVSD_BASE_DIV_MAX` bound card clock programming.
- Register offsets cover command/data setup (`MVSD_ARG_LOW`, `MVSD_CMD`, `MVSD_XFER_MODE`), response registers (`MVSD_RSP*`, `MVSD_AUTO_RSP*`), FIFO access, host control, clock/reset, interrupt status/enable, AutoCMD12, current byte/block counters, DMA address, and MBUS remapping windows.
- Command bits such as `MVSD_CMD_RSP_*`, `MVSD_CMD_CHECK_CMDCRC`, `MVSD_CMD_DATA_PRESENT`, `MVSD_UNEXPECTED_RESP`, and `MVSD_CMD_INDEX()` define the request command word.
- Transfer bits such as `MVSD_XFER_MODE_TO_HOST`, `MVSD_XFER_MODE_PIO`, `MVSD_XFER_MODE_AUTO_CMD12`, and `MVSD_XFER_MODE_STOP_CLK` control data direction, PIO/DMA mode, stop handling, and clock stopping.
- Interrupt definitions split normal events (`MVSD_NOR_CMD_DONE`, `MVSD_NOR_XFER_DONE`, FIFO events, SDIO card interrupt, AutoCMD12 done, error) from error status bits (`MVSD_ERR_CMD_TIMEOUT`, `MVSD_ERR_DATA_CRC`, `MVSD_ERR_XFER_SIZE`, and others).

## Control Flow

- `mvsdio.c` includes this header and uses the offsets with `readl()`/`writel()` to program each request.
- During request setup, command macros form `MVSD_CMD`, transfer macros form `MVSD_XFER_MODE`, and AutoCMD12 macros form `MVSD_AUTOCMD12_CMD`.
- During IRQ completion, normal interrupt bits determine whether command, data, FIFO, SDIO, or error handling is needed, while error bits are translated into MMC command/data/stop errors.
- During `set_ios`, host-control bits configure push-pull mode, 4-bit width, timeout, and clock stop behavior.

## Dependencies

- This header is self-contained apart from Linux integer and bit conventions already available to the including C file.
- Its only listed consumer in this work item is `mvsdio.c`.
- MBUS window definitions are consumed when `mvsdio.c` configures Marvell memory windows for controller DMA access.

## Integration Points

- The constants form the low-level ABI between the driver and the Marvell SDIO hardware.
- MMC core semantics are mapped into these definitions by `mvsdio.c`: response types, data direction, stop commands, SDIO IRQ, errors, and card clock/power state.
- DMA and PIO paths both depend on the same FIFO, block count/size, current remaining count, and interrupt bit definitions.

## Risks

- Many values are raw hardware bit positions. A typo or reuse for a different controller revision would compile but cause incorrect hardware programming.
- Response register packing is unusual; changes to `MVSD_RSP(i)` or response offsets would break response reconstruction in `mvsd_finish_cmd()`.
- Normal and error interrupt bits must stay distinct. Mixing status and enable masks can leave interrupts unacknowledged or mask real errors.
- Timeout and clock constants constrain `mvsd_set_ios()` and `mvsd_setup_data()`; incorrect values can cause overly slow operation or spurious timeouts.

## Test/Build Signals

- Header changes are validated by compiling `mvsdio.c`.
- Runtime signals include correct command responses, data completion interrupts, AutoCMD12 stop responses, SDIO card interrupts, and timeout/error reporting.
- Register-level debugging in `mvsdio.c` prints interrupt status, hardware state, and clock/divider values that can reveal mismatched bit definitions.

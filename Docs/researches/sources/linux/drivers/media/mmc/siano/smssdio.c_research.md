# Research: sources/linux/drivers/media/mmc/siano/smssdio.c

## Purpose
This file implements the SDIO transport driver for Siano SMS1xxx mobile digital TV devices. It connects SDIO probe, interrupt, and transfer operations to the common Siano core.

## Important APIs/Data Structures
- `smssdio_ids` maps Siano SDIO vendor/device IDs to board IDs.
- `struct smssdio_device` stores the SDIO function, registered Siano core device, and an optional split-message buffer.
- `smssdio_sendrequest()` is the Siano core transmit callback and writes command/data blocks to the SDIO data register.
- `smssdio_interrupt()` reads incoming card messages, handles split messages, performs endian conversion, and passes completed buffers to `smscore_onresponse()`.

## Control Flow
Probe allocates state, fills `smsdevice_params_t`, rejects unsupported Stellar handling, registers with the Siano core, enables the SDIO function, sets block size to 128 bytes, claims the SDIO IRQ, stores driver data, and starts the Siano device. Transmit claims the SDIO host, endian-adjusts the message, writes full blocks and a tail to `SMSSDIO_DATA`, then releases the host. Interrupt handling clears the level interrupt by reading `SMSSDIO_INT`, obtains or resumes a core buffer, reads the first block and any remaining aligned payload, handles fallback block-by-block reads, endian-adjusts the response, and delivers it to the core. Remove returns a pending split buffer, unregisters the core device, releases IRQ, disables the function, and frees state.

## Dependencies
- Linux MMC/SDIO function APIs, SDIO IDs, module infrastructure, allocation, firmware/delay headers, and DMA-capable buffers.
- Common Siano core APIs from `smscoreapi.h`, board metadata from `sms-cards.h`, and endian helpers from `smsendian.h`.

## Integration Points
- Binds SDIO hardware IDs to board definitions and common Siano MDTV core device types.
- The common core calls `smssdio_sendrequest()` to send messages to hardware.
- SDIO IRQ delivery feeds received messages back into common Siano response handling.

## Risks
- The code notes that all transfers target one data register while the increment-address bit must still be set; SDIO host behavior can affect fallback paths.
- Incoming buffers are aligned to 128 bytes, and split-message handling must preserve the buffer across interrupts.
- Remove explicitly notes the split-buffer cleanup is racy, so teardown during interrupt/message processing is sensitive.
- Stellar devices are matched but rejected because special handling is not implemented.

## Test/Build Signals
- Build with `CONFIG_SMS_SDIO_DRV` and common Siano support.
- Probe tests need supported Siano SDIO devices and should verify block-size setup, IRQ claim, and `smscore_start_device()` success.
- Runtime tests should cover transmit, normal receive, split receive, fallback block-by-block receive, hot-unplug, and module unload during idle and traffic.

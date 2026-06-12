# Research: sources/linux/drivers/staging/greybus/sdio.c

## Purpose
This file implements the Greybus SD/MMC host bridge. It exposes a remote Greybus SDIO controller as a Linux `mmc_host`, translating MMC core requests, IOS changes, card events, and data transfers into Greybus SDIO protocol operations.

## Important APIs/Data Structures
The central state is `struct gb_sdio_host`, which stores the Greybus connection, `gbphy_device`, `mmc_host`, current `mmc_request`, transfer limits, removal/card flags, locks, and request workqueue. Important entry points are the `mmc_host_ops` callbacks `gb_mmc_request()`, `gb_mmc_set_ios()`, `gb_mmc_get_cd()`, and `gb_mmc_get_ro()`. Protocol payloads include `gb_sdio_get_caps_response`, command, transfer, IOS, and event request/response structures.

## Control Flow
Probe creates and enables the Greybus connection, allocates an MMC host, fetches remote capabilities, initializes the workqueue, then registers the host. MMC requests are accepted synchronously by `gb_mmc_request()` but executed in `gb_sdio_mrq_work()` under runtime PM. Commands are sent with `GB_SDIO_TYPE_COMMAND`; data is split into payload-sized chunks and sent or received with `GB_SDIO_TYPE_TRANSFER`; stop commands can interrupt ongoing transfers through `xfer_stop`. Unsolicited card events are handled by `gb_sdio_request_handler()` and forwarded to `mmc_detect_change()`.

## Dependencies
The driver depends on the Greybus core, gbphy runtime PM helpers, MMC core, scatterlist helpers, workqueues, mutexes, and spinlocks. It also depends on Greybus SDIO protocol constants from the Greybus headers.

## Integration Points
It integrates upward with the Linux MMC subsystem and downward with a Greybus CPort. Runtime PM is coordinated through `gbphy_runtime_get_sync()` and `gbphy_runtime_put_autosuspend()`. Device matching is via `GBPHY_PROTOCOL(GREYBUS_PROTOCOL_SDIO)`.

## Risks
Transfer chunking depends on payload-size math and block-size alignment; bad remote capability data can reduce usable transfer size. Removal and event queuing share state with workqueue execution, so ordering is important. The stop-transfer path only signals the local loop; operations already in flight still rely on Greybus timeout/error behavior.

## Test/Build Signals
Build signals are successful compilation of the Greybus SDIO gbphy driver and resolution of MMC/Greybus protocol symbols. Runtime signals include `mmc_add_host()` success, `GET_CAPABILITIES` returning sane OCR/frequency/block limits, card insert/remove logs, and successful read/write requests through the MMC block or SDIO stack.

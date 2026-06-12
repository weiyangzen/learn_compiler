# Research: sources/linux/drivers/hid/intel-ish-hid/ishtp/loader.c

## Purpose
Implements host-assisted ISH firmware loading for newer platforms by selecting a firmware image, preparing DMA fragments, exchanging loader commands over a fixed ISHTP client, and recording firmware version data from the manifest.

## Important APIs/data structures
Main public entry is `ishtp_loader_work()`. Internal helpers include `loader_write_message()`, `loader_xfer_cmd()`, `prepare_dma_bufs()`, `release_dma_bufs()`, `_request_ish_firmware()`, `request_ish_firmware()`, `copy_manifest()`, and `copy_ish_version()`. Uses loader protocol structures from `loader.h`, Linux firmware API, DMI strings, CRC32 filename matching, coherent DMA buffers, and `struct ishtp_device` loader wait/buffer fields.

## Control flow
The work item requests firmware using increasingly general DMI/CRC-based names. It computes DMA fragment size/count, allocates coherent buffers, copies firmware chunks, and flushes cache. It retries up to three times through query, fragment transfer, and start commands. `loader_xfer_cmd()` writes a fixed-client message, waits for the loader response, validates response bit, command, and status. On success it logs loaded size and extracts base/project versions from an aligned manifest.

## Dependencies
Depends on Linux firmware loading, DMI, CRC32, DMA mapping, cache flushing, flexible-array helpers, wait queues, and ISHTP fixed-client write/read handling in `hbm.c`.

## Integration points
Queued by HBM startup when firmware advertises `ISHTP_SUPPORT_CAP_LOADER`. Fixed client address `ISHTP_LOADER_CLIENT_ADDR` routes responses back to `ishtp_loader_recv_msg()` in `hbm.c`, which wakes `wait_loader_recvd_msg`.

## Risks
Firmware filename selection depends on DMI string availability and CRC matching. `prepare_dma_bufs()` returns immediately on allocation failure and relies on cleanup to free earlier fragments. The loader protocol timeout is short, so slow firmware responses can abort retries. `copy_manifest()` searches aligned locations and silently skips version logging when absent.

## Test/build signals
Build requires firmware loader structs and fixed-client HBM APIs. Runtime signals include firmware request success, loader query/fragment/start ACKs, "firmware loaded" log, and optional base/project version logs. Missing firmware should leave the firmware waiting for a later retry as documented in comments.

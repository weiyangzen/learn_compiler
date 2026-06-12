# Research: sources/linux/drivers/nfc/nfcmrvl/fw_dnld.c

## Purpose
Implements the Marvell NFC firmware download state machine used by non-USB `nfcmrvl` transports. It requests a firmware image, validates the Marvell firmware header, resets the controller into BootROM, opens a proprietary NCI logical connection, streams helper/firmware chunks, boots the image, and reports completion to the NFC core.

## Important APIs/data structures
Key entry points are `nfcmrvl_fw_dnld_init()`, `nfcmrvl_fw_dnld_deinit()`, `nfcmrvl_fw_dnld_start()`, `nfcmrvl_fw_dnld_recv_frame()`, and `nfcmrvl_fw_dnld_abort()`. The file operates on `struct nfcmrvl_fw_dnld` embedded in `struct nfcmrvl_private`, including firmware pointers, state/substate, chunk offsets, a timer, a single-thread RX workqueue, and an RX skb queue. Local helpers build NCI data frames for `NCI_CORE_LC_CONNID_PROP_FW_DL`.

## Control flow
`nfcmrvl_fw_dnld_start()` rejects unsupported/empty requests, loads firmware, validates `NFCMRVL_FW_MAGIC` and PHY, selects helper or firmware binary, updates transport bootrom config, arms a 15 second timer, resets the chip, and waits for BootROM reset notification. RX frames are queued by `nfcmrvl_fw_dnld_recv_frame()` and processed in `fw_dnld_rx_work()`. States advance through reset, core init, reference clock config, host interface config, logical connection open, chunk download substates, connection close, and proprietary boot. On success or error, `fw_dnld_over()` releases firmware, cancels timers, optionally halts the chip, and calls `nfc_fw_download_done()`.

## Dependencies
Depends on Linux firmware loading, NCI core command/data helpers, timers, workqueues, skb queues, and Marvell private transport callbacks. The state machine expects exact NCI response byte patterns from BootROM and the helper protocol packet formats defined in `fw_dnld.h`.

## Integration points
Called from `main.c` through the NCI `.fw_download` operation. Transports enable support by setting `priv->support_fw_dnld` and provide `nci_update_config()` for UART/I2C/SPI speed changes. RX traffic is diverted here by `nfcmrvl_nci_recv_frame()` while `fw_download_in_progress` is set.

## Risks
Firmware header offsets and chunk lengths are trusted after only magic/PHY checks, so malformed firmware can drive out-of-bounds reads if the firmware loader supplies bad data. The state machine is strict about exact response lengths/patterns and may abort on minor controller variation. Timer and workqueue cleanup must remain synchronized with unregister/abort paths to avoid late completion after device removal.

## Test/build signals
Build coverage comes from the `nfcmrvl` core plus transports that set firmware download support. Runtime signals are NFC firmware download completion events, timeout/error logs from `FW loading`, raw socket NCI traces, and successful helper followed by firmware boot on UART/I2C/SPI devices.

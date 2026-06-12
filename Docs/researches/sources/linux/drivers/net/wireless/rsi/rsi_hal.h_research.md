# Research: sources/linux/drivers/net/wireless/rsi/rsi_hal.h

## Purpose
`rsi_hal.h` defines firmware-loading, bootloader, reset, descriptor, and host/HAL constants for RSI 91x devices. It is the shared contract between transport host-interface operations, firmware loading code, management descriptors, and TX descriptor preparation.

## Important APIs/data structures
- Device operating mode constants `DEV_OPMODE_*` and `DEV_OPMODE_PARAM_DESC` define supported Wi-Fi/BT combinations for module parameters.
- Flash and bootloader constants define chunk sizes, ping/pong buffer addresses, bootloader register addresses, command bytes, timeouts, and firmware status values.
- Watchdog, ULP, GSPI, and 9116 NWP register constants support reset and watchdog disable sequences used by USB/SDIO transports.
- Firmware image constants include flash offsets, LMAC version offsets, alignment sizes, 9116 magic word, and memory access control bits.
- `struct bl_header`, `struct ta_metadata`, `struct bootload_entry`, and `struct bootload_ds` describe bootloader metadata and download descriptors.
- `struct rsi_mgmt_desc`, `struct rsi_data_desc`, and `struct rsi_bt_desc` are packed descriptors prepended to management, data, and Bluetooth frames.
- Function prototypes expose HAL operations: `rsi_hal_device_init()`, descriptor preparation for management/data/beacon, packet send to bus, and BT packet send.

## Control flow
This header has no executable flow, but it defines the constants used during firmware initialization and packet transmission. Transport probes call `rsi_hal_device_init()`, whose implementation uses bootloader command bytes, ping/pong addresses, flash limits, firmware alignment, and host-interface callbacks to load or validate firmware. TX code calls descriptor preparation helpers, which use the packed descriptor structures defined here before passing packets to `rsi_send_pkt_to_bus()` and then the active SDIO/USB host ops.

Reset and watchdog control flows in transport files use the register constants from this header. USB reset, for example, writes ThreadArch hold and watchdog registers using `RSI_TA_HOLD_REG`, `SWBL_REGOUT`, ULP/9116 watchdog constants, and GSPI ULP access definitions.

## Dependencies
- Kernel endian and bit macros.
- `struct rsi_hw`, `struct rsi_common`, and SKB types from surrounding RSI headers/source includes.
- Transport implementations of `struct rsi_host_intf_ops` in SDIO and USB files.
- HAL implementation source outside this work item.

## Integration points
- Included by common, management, USB, SDIO, and HAL implementation files.
- Operating-mode constants are exposed as module parameter descriptions for SDIO and USB transports.
- Descriptor structures are the bridge between mac80211/BT SKBs and firmware queue formats.
- Firmware loading constants are shared by transports so HAL can load images over either bus.

## Risks
- Packed descriptor layout is firmware ABI; field changes can break all TX/RX command handling.
- Bootloader command constants and timeout values are hardware-sensitive; incorrect updates can brick firmware load until power cycle.
- Comments include a `//400K` style comment in a header, which is accepted in kernel C but should be preserved deliberately.
- 9113/9116 offsets and register sizes differ; using the wrong constants can corrupt memory or read wrong firmware version fields.
- Function prototypes must remain compatible with the implementation and transport host ops.

## Test/build signals
- Build signals: all users compile with consistent descriptor sizes and HAL prototypes; SDIO/USB module parameters render the operating-mode description.
- Runtime success signals: firmware load completes, LMAC version is read correctly, descriptors produce accepted management/data frames, and reset/watchdog writes succeed for both supported models.
- Failure signals: bootloader timeout, CRC/check failure, bad firmware status, invalid descriptor queue selection, or model-specific reset failures.

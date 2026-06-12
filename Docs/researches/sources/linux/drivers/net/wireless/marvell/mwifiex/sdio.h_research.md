# Research: sources/linux/drivers/net/wireless/marvell/mwifiex/sdio.h

## Purpose

`sdio.h` defines the SDIO-specific constants, firmware names, register maps, card/device descriptors, multi-port aggregation state, and small inline helpers used by the mwifiex SDIO transport implementation. It is the shared contract between `sdio.c` and the common mwifiex adapter state for SDIO devices.

The header is not a generic SDIO abstraction. It encodes firmware ABI details for mwifiex SDIO chips: control/data port numbering, interrupt bits, CMD53 new-mode selectors, aggregation address layout, firmware dump registers, and chip capability flags.

## Important APIs and Data Structures

- Firmware name macros include `SD8786_DEFAULT_FW_NAME`, `SD8787_DEFAULT_FW_NAME`, `SD8797_DEFAULT_FW_NAME`, `SD8897_DEFAULT_FW_NAME`, `SD8887_DEFAULT_FW_NAME`, `SD8801_DEFAULT_FW_NAME`, `SD8977_DEFAULT_FW_NAME`, `SD8978_SDIOUART_FW_NAME`, `SD8987_DEFAULT_FW_NAME`, `SD8997_DEFAULT_FW_NAME`, and `SD8997_SDIOUART_FW_NAME`.
- SDIO mode and port constants include `BLOCK_MODE`, `BYTE_MODE`, `MWIFIEX_SDIO_IO_PORT_MASK`, `MWIFIEX_SDIO_BYTE_MODE_MASK`, `SDIO_MPA_ADDR_BASE`, `CTRL_PORT`, `CTRL_PORT_MASK`, `REG_PORT`, `MEM_PORT`, `CMD_PORT_SLCT`, and new-mode command-port interrupt/status bits.
- Interrupt and card-ready constants include `UP_LD_HOST_INT_MASK`, `DN_LD_HOST_INT_MASK`, `UP_LD_HOST_INT_STATUS`, `DN_LD_HOST_INT_STATUS`, `CARD_INT_STATUS_REG`, `CARD_IO_READY`, and `DN_LD_CARD_RDY`.
- Aggregation macros (`MP_TX_AGGR_IN_PROGRESS`, `MP_TX_AGGR_BUF_HAS_ROOM`, `MP_TX_AGGR_BUF_PUT`, `MP_TX_AGGR_PKT_LIMIT_REACHED`, `MP_TX_AGGR_BUF_RESET`, `MP_RX_AGGR_PKT_LIMIT_REACHED`, `MP_RX_AGGR_IN_PROGRESS`, `MP_RX_AGGR_BUF_HAS_ROOM`, `MP_RX_AGGR_BUF_RESET`) manipulate multi-port aggregation state embedded in `struct sdio_mmc_card`.
- `struct mwifiex_sdio_mpa_tx` tracks TX aggregate buffer pointer, length, packet count, port bitmap, start port, enable flag, buffer size, and packet limit.
- `struct mwifiex_sdio_mpa_rx` tracks the analogous RX aggregate state plus `len_arr` for per-packet receive lengths.
- `struct mwifiex_sdio_card_reg` is the per-chip register map. It covers start ports, firmware helper base registers, polling/status registers, host interrupt registers, strap/status registers, bitmap/length registers, command-port length/config registers, and firmware dump registers.
- `struct sdio_mmc_card` is the SDIO runtime card state. It stores the `sdio_func`, `mwifiex_adapter`, firmware names, register map, port/bitmap state, aggregation configuration, feature flags, work item, and work flags.
- `struct mwifiex_sdio_device` is the immutable per-device descriptor copied into `struct sdio_mmc_card` during probe.
- `mwifiex_sdio_cmdrsp_complete()` and `mwifiex_sdio_event_complete()` free SDIO-owned skb responses/events.
- `mp_rx_aggr_port_limit_reached()`, `mp_tx_aggr_port_limit_reached()`, and `mp_rx_aggr_setup()` implement small aggregation state decisions used by `sdio.c`.

## Control Flow

This header shapes SDIO control flow by defining state and operations rather than executing a full flow itself. During probe, `sdio.c` copies a `struct mwifiex_sdio_device` into a runtime `struct sdio_mmc_card`; the fields defined here determine firmware selection, port count, aggregation sizes, new-mode support, firmware dump support, and host-MLME behavior.

During initialization, `struct mwifiex_sdio_card_reg` tells `sdio.c` which registers to read for I/O port values, firmware status, interrupt masks, read/write bitmaps, receive lengths, command-port lengths, and firmware dump ranges. New-mode constants such as `CMD53_NEW_MODE`, `CMD_PORT_RD_LEN_EN`, `CMD_PORT_AUTO_EN`, `CMD_PORT_SLCT`, and `MEM_PORT` determine the alternate command/data-port flow.

During TX aggregation, `MP_TX_AGGR_BUF_PUT()` appends a packet into the aggregate buffer, records the first port, computes the aggregate port bitmap differently around wraparound, and increments packet count. `mp_tx_aggr_port_limit_reached()` checks whether enough ports have been consumed to force a flush. `MP_TX_AGGR_BUF_RESET()` clears the state after sending.

During RX aggregation, `mp_rx_aggr_setup()` records receive length, start port, port bitmap, and packet count. `mp_rx_aggr_port_limit_reached()` decides whether the current port sequence crosses the allowed aggregation port window. `MP_RX_AGGR_BUF_RESET()` clears aggregate state after receiving and decoding the aggregate buffer.

Completion callbacks are installed through `sdio_ops` in `sdio.c`. When common command/event handling is done with the skb, the inline helpers release it with `dev_kfree_skb_any()`.

## Dependencies

The header depends on Linux MMC/SDIO headers for `struct sdio_func`, SDIO IDs, MMC host/card definitions, and completion primitives. It includes `main.h` for mwifiex adapter types and transport constants.

The data structures depend on constants from the rest of mwifiex, including `MWIFIEX_MAX_FUNC2_REG_NUM`, `MWIFIEX_SDIO_BLOCK_SIZE`, packet type/header assumptions, and adapter/card fields referenced by macros. `sdio.c` is the primary consumer, but common mwifiex code indirectly depends on these definitions through `adapter->card` and SDIO-specific `if_ops`.

## Integration Points

- `sdio.c` uses all register maps, device descriptors, aggregation macros, and inline helpers defined here.
- Common mwifiex core sees SDIO-specific behavior through `struct sdio_mmc_card` stored as `adapter->card` and through `mwifiex_if_ops` callbacks.
- Firmware packaging and module metadata depend on the firmware-name macros also listed in `sdio.c` as `MODULE_FIRMWARE()`.
- Runtime power, dump, and feature behavior depends on capability flags in `struct mwifiex_sdio_device` and `struct sdio_mmc_card`, including `supports_sdio_new_mode`, `has_control_mask`, `can_dump_fw`, `fw_dump_enh`, `can_auto_tdls`, `can_ext_scan`, `fw_ready_extra_delay`, and `host_mlme`.
- Aggregation setup integrates with command responses such as SDIO single-port RX aggregation and packet aggregation controls handled outside this header.

## Risks

- The aggregation macros directly mutate card state and use pointer arithmetic/memmove without runtime bounds beyond the `*_HAS_ROOM` checks done by callers. Misordered caller checks can overflow aggregate buffers or corrupt port bookkeeping.
- Port bitmap calculations differ for legacy and new SDIO modes. Off-by-one errors around `start_port`, `curr_*_port`, `mp_end_port`, and wraparound can make the host read or write the wrong port.
- `struct mwifiex_sdio_card_reg` is a firmware/hardware ABI. Adding or reordering fields requires all chip register table initializers in `sdio.c` to remain correct.
- Feature flags in `struct mwifiex_sdio_device` are copied into mutable runtime state. Incorrect defaults can expose unsupported firmware features such as extended scan, auto TDLS, enhanced dump, or host MLME.
- Inline completion callbacks always free the skb. Any future transport path that expects to retain or reuse command/event skb storage would need a different ownership contract.
- `struct mwifiex_sdio_card_reg` contains duplicate-looking fields such as firmware dump endpoints; initializer consistency is important because the compiler will not catch semantic register mixups.

## Test and Build Signals

- Build signals: this header must compile with Linux MMC/SDIO headers and `main.h`; changes should be validated by rebuilding the mwifiex SDIO driver.
- Static signals: all `struct mwifiex_sdio_card_reg` initializers in `sdio.c` should still match the field order after any header edit.
- Aggregation signals: TX/RX traffic should pass with aggregation enabled, disabled, and at packet/port limits; wraparound cases should be exercised because helpers explicitly handle `curr_*_port < start_port`.
- New-mode signals: chips with `supports_sdio_new_mode` should use command-port length/config registers and new-mode port-limit calculations, while older chips should keep legacy bitmap behavior.
- Firmware signals: module firmware declarations should continue to match firmware-name macros, and userspace firmware loading should request the expected path for each chip ID.

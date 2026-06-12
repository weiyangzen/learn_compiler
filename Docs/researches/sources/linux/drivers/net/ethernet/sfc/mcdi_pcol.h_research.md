# Research: sources/linux/drivers/net/ethernet/sfc/mcdi_pcol.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_cd0c12ec1598_0001: lines 1-5381
- chunk_9df7ae59c812_0002: lines 5382-10731
- chunk_5f0116307b43_0003: lines 10732-15424
- chunk_12c040c90126_0004: lines 15425-19483
- chunk_1b98db591d89_0005: lines 19484-24509
- chunk_de1849bc52a9_0006: lines 24510-25920

## Synthesized Findings

### chunk_cd0c12ec1598_0001 lines 1-5381

# Chunk Research: chunk_cd0c12ec1598_0001

Source: `sources/linux/drivers/net/ethernet/sfc/mcdi_pcol.h`  
Line range: 1-5381

## Scope

This chunk is the opening section of a generated Solarflare/Xilinx SFC MCDI protocol header. It contains no executable functions; its public surface is a large set of C preprocessor constants that describe firmware protocol versions, shared-memory layout, bit fields, command IDs, request/response payload layouts, event layouts, and enumerations used by the SFC network driver and firmware.

The chunk begins at the include guard and ends in the middle of the `MC_CMD_ETH_TECH` structure definition, after defining `MC_CMD_ETH_TECH_200GBASE_LR4_ER4_FR4`.

## APIs And Data Contracts

- Boot and shared memory constants:
  - `MC_FW_STATE_*`, `MC_FW_WARM_BOOT_OK`, `MC_FW_TEPID_BOOT_OK`, `MC_FW_RECOVERY_MODE_PCIE_INIT_OK`, and `MC_FW_BIST_INIT_OK` describe firmware reset/boot state bits.
  - `MC_SMEM_*` defines Siena MC shared memory offsets, PDU size, PTP time offset, and status dwords.
  - `MC_STATUS_DWORD_REBOOT`, `MC_STATUS_DWORD_ASSERT`, and `MC_FW_VERSION_IS_BOOTLOADER()` are status/version helpers.

- MCDI transport framing:
  - `MCDI_PCOL_VERSION` is `2`; the comments require drivers to support at least v0 and the current protocol.
  - `MCDI_HEADER_*` defines the 32-bit request/response header: command code, resync bit, data length, sequence number, epoch/error/response bits, and xflags.
  - `MCDI_HEADER_XFLAGS_EVREQ` requests event completion; `MCDI_HEADER_XFLAGS_DBRET` requests/signals early doorbell return.
  - `MCDI_CTL_SDU_LEN_MAX_V1`, `_V2`, and `MCDI_CTL_SDU_LEN_MAX` set payload maxima, with MCDI2 allowing 0x400 bytes.

- Command-number extension and boot ROM:
  - `MC_CMD_CMD_SPACE_ESCAPE_0` through `_7` reserve escape commands.
  - `SIENA_*`, `HUNT_*`, and `MEDFORD_*_BOOTROM_*_VEC` identify boot ROM copycode, recovery, and noflash vectors.
  - `MC_CMD_GET_VERSION_V0_SUPPORTED_FUNCS` describes the boot ROM MCDI v0 supported command bitmap.

- Error ABI:
  - `MC_CMD_ERR_*` maps public MCDI errors to Linux/POSIX-like numbers where possible and Solarflare-specific ranges around `0x1000`.
  - `MC_CMD_ERR_ARG_OFST` adds the v2 optional failing-argument index after the errno.
  - Proxy authorization is represented by `MC_CMD_ERR_PROXY_PENDING`, `MC_CMD_ERR_PROXY_INPROGRESS`, and `MC_CMD_ERR_PROXY_UNEXPECTED`, with a handle at `MC_CMD_ERR_PROXY_PENDING_HANDLE_OFST`.

- Common platform and MAE enums:
  - `PCIE_INTERFACE_*` names stable PCIe interface IDs, including `PCIE_INTERFACE_CALLER`.
  - `MC_CMD_CLIENT_ID_SELF` is the caller-client sentinel.
  - MAE definitions include field support statuses, conntrack VNI modes, match fields (`MAE_FIELD_*`), encapsulation types, mport end selection, counter types, null counter ID, table IDs, and table field IDs.
  - `TABLE_ID_*` and `TABLE_FIELD_ID_*` are not direct command payloads here, but they form the ABI used by later table-management and MAE commands.

- MCDI events:
  - `FSE_AZ_EV_CODE_MCDI_EVRESPONSE` and `MCDI_EVENT_*` define the 64-bit event format.
  - Event fields cover command completion, legacy and v2 link changes, port link/module changes, sensors, firmware alerts, FLR, TX/RX errors and flushes, PTP timestamps/faults, AOE/MUM/SUC faults, proxy request/response, early doorbell return, dynamic sensors, descriptor proxy state, mport journal changes, enum-ports changes, and artificial test events.
  - `MCDI_EVENT_CODE_*` enumerates the event type namespace. Several event comments explicitly tell drivers to call commands defined later or in other chunks when generation counters or journals change.

- Command payload definitions in this chunk:
  - `MC_CMD_READ32` (`0x1`) and `MC_CMD_WRITE32` (`0x2`) define direct MC memory access payloads. READ32 is privileged as admin despite being conceptually insecure for shmboot compatibility; WRITE32 remains `SRIOV_CTG_INSECURE`.
  - `MC_CMD_GET_BOOT_STATUS` (`0x5`) reports boot offset and watchdog/primary/backup flags.
  - `MC_CMD_GET_ASSERTS` (`0x6`) reports assertion state and saved CPU/register information; V2 adds MicroBlaze special function registers, V3 adds firmware build/version metadata.
  - `MC_CMD_LOG_CTRL` (`0x7`) controls log destination, including UART and event queue.
  - `MC_CMD_GET_VERSION` (`0x8`) has V0, base, EXT, and V2-V5 responses for firmware, SUC/CMC, FPGA, board, datapath, SoC, bundle, and validity flags.
  - `MC_CMD_PTP` (`0xb`) multiplexes many PTP operations via an input `CMD` opcode: enable/disable, transmit, read NIC time, status, adjust clock, synchronize, manufacturing tests, FPGA read/write, filters, clock source, PPS, attributes, timestamp corrections, time-event subscriptions, sync status, and sync timeout.
  - `MC_CMD_GET_BOARD_CFG` (`0x18`) exposes board type, subtype, control flags, MAC base/count/stride, capsule info, firmware subtype list, and similar board metadata.
  - `MC_CMD_DRV_ATTACH` (`0x1c`) records driver attach/preboot/subvariant/VI-spreading/link-change preferences and optional driver version, returning previous state and function flags.
  - `MC_CMD_PORT_RESET` and `MC_CMD_ENTITY_RESET` share command ID `0x20`; `PORT_RESET` is deprecated, and `ENTITY_RESET` adds a flag for function resource reset.
  - `MC_CMD_PUTS` (`0x23`) is an insecure debug/string output command to UART and/or network port.
  - `MC_CMD_GET_PHY_CFG` (`0x24`) reports PHY presence, supported capabilities, port/channel, stats mask, name, media type, MMD mask, and revision. V2 accepts a `MAE_LINK_ENDPOINT_SELECTOR` target.
  - `MC_CMD_START_BIST` (`0x25`) starts PHY/serdes/MC/port/register BIST tests.
  - `MC_CMD_POLL_BIST` (`0x26`) returns BIST status and optional PHY- or memory-specific diagnostic payloads.
  - `MC_CMD_GET_LOOPBACK_MODES` (`0x28`) reports supported loopback bitmasks by link speed, with V2 adding 25G/50G/100G and V3 adding 200G.
  - `AN_TYPE`, `FEC_TYPE`, and the start of `MC_CMD_ETH_TECH` define structured 32-bit/16-byte representations for autonegotiation, FEC, and Ethernet technology identifiers.

## Control Flow

The file encodes protocol flow rather than executable control flow:

- MCDI requests are described as single outstanding request/response transactions through shared memory or events. The sequence number, response bit, error bit, and optional event-completion xflag define how host-side code should match replies to requests.
- Event completion flow is visible through `MCDI_EVENT_CODE_CMDDONE`, `MCDI_EVENT_CMDDONE_*`, and `MCDI_EVENT_LEVEL_{INFO,ERR}`. Error completion can also indicate firmware reboot when the data length is zero.
- Proxy authorization flow is represented by `MC_CMD_ERR_PROXY_PENDING`, `MCDI_EVENT_CODE_PROXY_REQUEST`, and `MCDI_EVENT_CODE_PROXY_RESPONSE`; drivers receiving pending authorization must wait for the proxy response and then resend or reject based on the response code.
- Early doorbell return flow is represented by `MCDI_HEADER_XFLAGS_DBRET` and `MCDI_EVENT_CODE_DBRET`; the command is accepted but not complete, allowing later completion through normal command-done signaling.
- PTP is an internal subcommand dispatcher: one command ID, `MC_CMD_PTP`, uses `MC_CMD_PTP_IN_CMD` to select the operation-specific request/response layouts.
- BIST is a two-step workflow: `MC_CMD_START_BIST` starts a selected test, and `MC_CMD_POLL_BIST` is repeatedly polled until `RUNNING`, `PASSED`, `FAILED`, or `TIMEOUT`.
- `MC_CMD_DRV_ATTACH` controls later event behavior: setting `WANT_V2_LINKCHANGES` causes firmware to send `MCDI_EVENT_CODE_LINKCHANGE_V2` and module-change events instead of legacy link-change events.
- Dynamic sensors, mport journals, descriptor proxy events, and enum-ports changes are notification-driven flows: event payloads carry generation/handle data and comments instruct drivers to refresh state using related commands.

## State And Invariants

- All offsets, lengths, low-bit numbers, and widths are ABI state. Consumers must treat them as packed firmware wire-format definitions, not as C structure layouts.
- Several fields alias the same offset with different semantic names, especially timestamp `seconds/major` and `nanoseconds/minor`, PTP event data, and old/new link-change formats. Correct interpretation depends on command version, event code, and reported time format.
- Variable-length payloads use generated `LEN(num)` and `NUM(len)` macros with separate MCDI v1 and MCDI2 maxima. Drivers must enforce the maximum matching the negotiated protocol.
- Many response variants are prefix-compatible but grow over time (`GET_ASSERTS`, `GET_VERSION`, `GET_LOOPBACK_MODES`, PTP attributes). Host code should gate parsing by returned length and validity flags.
- Bitmask enums are explicitly marked by comments such as `enum property: bitmask` or `bitshift`; the numeric values are bit positions in some cases and direct enum values in others. Mixing those interpretations is a recurring risk.
- Some null/sentinel values are all ones (`PCIE_INTERFACE_CALLER`, `MC_CMD_CLIENT_ID_SELF`, `MAE_COUNTER_ID_NULL`, firmware `ANY`, `MC_CMD_FW_DONT_CARE`) and must not be mistaken for valid object IDs.
- Privilege categories (`SRIOV_CTG_*`) are referenced per command but defined elsewhere. This chunk only binds command numbers to categories.

## Dependencies

- This header depends on the wider SFC driver MCDI encoding/decoding helpers to read/write fields using `_OFST`, `_LEN`, `_LBN`, and `_WIDTH`.
- Privilege category symbols such as `SRIOV_CTG_ADMIN`, `SRIOV_CTG_GENERAL`, `SRIOV_CTG_INSECURE`, `SRIOV_CTG_LINK`, and `SRIOV_CTG_ADMIN_TSA_UNBOUND` are external to this chunk.
- Several comments reference external design/spec documents, including `SF-123102-TC`, `SF-122927-TC`, `SF-116728-SW`, and `XN-200147-AN`; the header does not include those semantics beyond IDs and brief comments.
- `MAE_LINK_ENDPOINT_SELECTOR` is referenced by `GET_PHY_CFG_IN_V2` and `GET_LOOPBACK_MODES_IN_V2`, but its full structure definition is not visible as a standalone block in this chunk; only flattened target-field aliases are present here.
- Event and enum comments reference commands outside this line range: `MC_CMD_LINK_CTRL`, `MC_CMD_SET_MAC`, `MC_CMD_DYNAMIC_SENSORS_LIST`, `MC_CMD_DESC_PROXY_FUNC_CONFIG_SET`, `MC_CMD_DESC_PROXY_FUNC_CONFIG_COMMIT`, `MC_CMD_MAE_MPORT_READ_JOURNAL`, `MC_CMD_ENUM_PORTS`, `MC_CMD_TABLE_LIST`, and later MAE/table commands.

## Risks

- Generated-header churn is high risk for manual edits. Any hand change to offsets, lengths, or bit positions can silently break the host/firmware ABI.
- The file has many overlapping IDs and aliases:
  - `MC_CMD_PORT_RESET` and `MC_CMD_ENTITY_RESET` both use `0x20`.
  - `MC_CMD_PTP_OP_GET_TIME_FORMAT` and `MC_CMD_PTP_OP_GET_ATTRIBUTES` both use opcode `0x16`.
  - Several bit definitions share bit positions for legacy/development compatibility, such as VI-spreading flags.
- Comments contain some stale or misleading wording, for example READ32/WRITE32 descriptions say "32byte words" while fields are 32-bit words; code should follow lengths, not prose.
- Some command payloads expose sensitive or dangerous operations (`WRITE32`, `PUTS`, FPGA read/write, clock adjustment, BIST/reset). Their safety depends on privilege checking outside this header.
- Drivers parsing `MC_CMD_POLL_BIST_OUT` must validate both output length and PHY type before consuming variant payloads, as explicitly documented in the command comment.
- Time handling is version-sensitive. PTP timestamps can be seconds/nanoseconds, major/minor, 32-bit or extended 64-bit major seconds, and may include sync-status flags in fields that otherwise carry minor timestamp bits.
- MAE/table field IDs are broad and only partially supported by firmware at runtime. Comments state that command responses such as `MC_CMD_TABLE_LIST` define actual support; callers must not assume every ID listed here is supported.
- The chunk ends mid-definition of `MC_CMD_ETH_TECH`; any analysis or generated bindings for Ethernet technology identifiers must include the next chunk before treating the enum/structure as complete.

## Unresolved Cross-Chunk References

- `MC_CMD_ETH_TECH` continues past line 5381; the remaining technology values, any `LBN/WIDTH` fields, and any sentinel values are in the next chunk.
- Link control, link state, MAC configuration, PHY stats, MAC stats, sensor commands, NVRAM commands, MAE commands, table commands, descriptor proxy commands, and enum-ports commands are referenced but defined later in the header.
- `MCDI_EVENT_LINKCHANGE_V2_FCNTL` points to `MC_CMD_SET_MAC/MC_CMD_SET_MAC_IN/FCNTL`, which is outside this chunk.
- Dynamic sensor events require `DYNAMIC_SENSORS_LIST` and related commands outside this chunk to resolve handles/generation counts.
- Port handle events require `MC_CMD_ENUM_PORTS` outside this chunk to map handles to network ports.
- MAE table IDs and field IDs require later `MC_CMD_TABLE_*` and `MC_CMD_MAE_*` definitions to understand allocation, insertion, deletion, capability discovery, and runtime support.
- Privilege category definitions and field access helper macros are not in this chunk, so this report cannot confirm enforcement behavior.


### chunk_9df7ae59c812_0002 lines 5382-10731

# Chunk Research: chunk_9df7ae59c812_0002

Source: `sources/linux/drivers/net/ethernet/sfc/mcdi_pcol.h`, lines 5382-10731.

## Scope

This chunk is a generated MCDI protocol definition region for Solarflare/Xilinx SFC networking firmware. It defines wire-format constants only: command IDs, privilege categories, request/response lengths, field offsets, bit positions, enum values, and variable-length array helpers. There is no executable C control flow in this slice, but the layout macros are consumed by driver code that builds and parses MCDI messages.

Major areas covered:

- Ethernet technology, link status, pause, FEC/autoneg, loopback, flow-control, link-control, and link-state protocol definitions.
- Legacy and newer link/MAC configuration and statistics commands.
- Wake-on-LAN, PHY/media, sensor, dynamic sensor, workaround, reboot, and NVRAM command layouts.
- Newer network-port handle APIs for port enumeration, port-scoped MAC/link/module operations, port events, and port statistics.
- Legacy and newer NVRAM partition type enumerations, ending mid-enum at `NVRAM_PARTITION_TYPE_BUNDLE_LOG`.

## APIs And Data Definitions

### Link and PHY protocol structures

- `MC_CMD_ETH_TECH` continues from the previous chunk and defines Ethernet technology bit indices through high-speed 100G/200G/400G modes, `MC_CMD_ETH_TECH_AUTO`, `MC_CMD_ETH_TECH_25GBASE_LR_ER`, `MC_CMD_ETH_TECH_100GBASE_CR10`, and `MC_CMD_ETH_TECH_NONE`. The field is a 128-bit bitshift domain, used by auto-negotiation and port capability masks.
- `MC_CMD_LINK_STATUS_FLAGS` is a 64-bit status flag structure for link diagnostics. Flags cover overall link up, PHY/module absence or faults, PMD/PMA/PCS/FEC health, autonegotiation failures, and link-training failures.
- `MC_CMD_PAUSE_MODE`, `MC_CMD_ETH_AN_FIELDS`, `MC_CMD_LOOPBACK_V2`, `MC_CMD_FCNTL`, and `MC_CMD_LINK_FLAGS` define reusable structures/enums for pause advertisement, Clause 73 autonegotiation fields, loopback modes, flow control modes, and link control flags.
- `MC_CMD_LINK_CTRL` (`0x6b`, `SRIOV_CTG_LINK`) writes the newer unified port link configuration using a `PORT_HANDLE`. Its request includes control flags, advertised technology and pause masks, requested/forced FEC, forced technology, module-change sequence number, and loopback. It has no response body.
- `MC_CMD_LINK_STATE` (`0x6c`, `SRIOV_CTG_LINK`) reads the newer unified link state by `PORT_HANDLE`. Response versions report status flags, configured technology/FEC/pause/loopback, advertised/link-partner/supported abilities, control flags, link and module sequence numbers, local AN support, and in V3 explicit speed and full-duplex status.
- Legacy `MC_CMD_GET_LINK` (`0x29`) and `MC_CMD_SET_LINK` (`0x2a`) remain defined. V2/V3 variants add MAE link endpoint selectors and module-change sequence handling. Their fields use older capability bitmasks from `MC_CMD_GET_PHY_CFG_OUT/SUPPORTED_CAP`, not the newer 128-bit `MC_CMD_ETH_TECH` ability shape.
- `MC_CMD_SET_ID_LED` (`0x2b`) defines LED state values `OFF`, `ON`, and `DEFAULT`.
- `MC_CMD_GET_PHY_STATE` (`0x43`) reports `OK` or `ZOMBIE`; V2 allows a `MAE_LINK_ENDPOINT_SELECTOR` target.
- `MC_CMD_GET_PHY_MEDIA_INFO` (`0x4b`) reads decoded media pages, including DSFP bank/page packing and a V2 target selector.

### MAC configuration and statistics

- `MC_CMD_SET_MAC` (`0x2c`) defines legacy MAC configuration request variants. Fields include MTU, drain, MAC address, reject-unicast/broadcast flags, flow control, include-FCS flag, and in extended/V3 forms a control mask and MAE target selector. `MC_CMD_SET_MAC_V2_OUT` returns the configured MTU.
- `MC_CMD_MAC_FLAGS`, `MC_CMD_TRANSMISSION_MODE`, and `MC_CMD_MAC_CONFIG_OPTIONS` define reusable newer MAC-control domains.
- `MC_CMD_MAC_CTRL` (`0x1df`, `SRIOV_CTG_LINK`) is the newer port-handle MAC configuration API. It applies only selected fields indicated by `CONTROL_FLAGS`: address, max frame length, flow control, transmission mode, and include-FCS. V2 adds an 8-bit QBB priority flow-control mask.
- `MC_CMD_MAC_STATE` (`0x1e0`) reads newer MAC state by port handle, echoing configured max frame length, negotiated flow control, MAC address, MAC fault flags, flags, transmission mode, and control flags.
- `MC_CMD_PHY_STATS` (`0x2d`) exposes legacy 32-bit PHY statistics, either via DMA or response payload, indexed by enums from OUI through Clause 22 link-up.
- `MC_CMD_MAC_STATS` (`0x2e`) exposes legacy 64-bit MAC statistics, with DMA/no-DMA request forms and V2 target selector. Statistic indices include generation markers, TX/RX packet/byte/class counters, PM/RXDP counters, vAdapter counters, FEC counters, CTPIO counters, RXDP HLB counters, and link toggles across response versions V1-V5.
- `MC_CMD_STAT_ID` and `MC_CMD_STAT_DESC` define a newer typed statistic identifier/descripter format. The statistic ID encodes a source (`MARKER`, `MAC`, `PHY`) plus per-source stat IDs; descriptors map stat IDs to DMA-buffer indices.
- `MC_CMD_MAC_STATISTICS_DESCRIPTOR` (`0x1e3`) returns a paged descriptor list for a port, including DMA buffer size, entry size, entry count, and `MORE_ENTRIES`.
- `MC_CMD_MAC_STATISTICS` (`0x1e4`) retrieves stats using the descriptor-defined layout, either through DMA or response data.
- `MC_CMD_GET_NETPORT_STATISTICS` (`0x1fa`) is a closely related port-statistics API with similar DMA/periodic flags and a response array of 8-byte counter values. Its periodic interval field is 17 bits starting at bit 15, unlike `MC_CMD_MAC_STATISTICS` where it is 16 bits starting at bit 16.

### Wake-on-LAN, workarounds, and events

- `MC_CMD_WOL_FILTER_SET`, `REMOVE`, `RESET`, and `GET` (`0x32`, `0x33`, `0x34`, `0x45`) define wake filters for magic packet, Windows magic packet, IPv4/IPv6 SYN, bitmap, and link up/down. `SET` returns a filter ID; `REMOVE` and `GET` operate on that ID.
- `MC_CMD_WORKAROUND` (`0x4a`) toggles firmware workarounds by bug number. Bug 26807 may return an extended response indicating whether FLR was performed.
- `EVENT_MASK` plus `MC_CMD_SET_NETPORT_EVENTS_MASK`, `MC_CMD_GET_NETPORT_EVENTS_MASK`, and `MC_CMD_GET_SUPPORTED_NETPORT_EVENTS` (`0x1e9`-`0x1eb`) manage delivery of port link-change and module-change events. Event delivery defaults disabled after start-of-day or control-interface reset.

### NVRAM commands and partition identifiers

- `MC_CMD_NVRAM_TYPES`, `INFO`, `UPDATE_START`, `READ`, `WRITE`, `ERASE`, `UPDATE_FINISH`, `TEST`, `PARTITIONS`, and `METADATA` define the legacy virtual NVRAM APIs.
- NVRAM operations use partition type IDs, offsets, lengths, and variable payloads with MCDI v1/v2 max lengths. Many operations require `PHY_LOCK` for PHY partitions and return `EINVAL`/`EACCES`; update start/finish may return `EPERM` when TSA-bound adapters restrict partition types.
- `MC_CMD_NVRAM_INFO_OUT` and `V2_OUT` expose size, erase size, physical device/address, and flags including protected, TLV, read-only, A/B, write-only, sequential-write, CRC/CMAC-related bits.
- `MC_CMD_NVRAM_READ_IN_V2` adds an A/B read mode: default/current/backup. This supports read-modify-write-verify while holding the update lock.
- `MC_CMD_NVRAM_UPDATE_START_V2_IN` and `FINISH_V2_IN` add verify-result, background, poll, and abort flags. `FINISH_V2_OUT` and `FINISH_V3_OUT` define detailed verification result codes, including secure-image signature, bundle, hash, config, pending, and unknown-type outcomes. V3 adds required action reporting and an 80-byte user-facing error string for bad config.
- `MC_CMD_REBOOT` (`0x3d`) reboots the management controller, optionally after assertion.
- `NVRAM_PARTITION_TYPE` begins near the end of this chunk and maps 16-bit partition IDs for MC/NMC firmware, expansion ROM, static/dynamic/user config, logs, dumps, license, PHY range, FPGA/FC/MUM partitions, UEFI/PXE logs, scratch/spare/manufacturing/status/defaults/FRU/bundle partitions. The enum continues past the chunk boundary.

### Sensors

- `MC_CMD_SENSOR_INFO` (`0x41`) reports supported fixed sensors and threshold ranges. This chunk includes page-aware sensor masks, the next-page bit, many sensor IDs, and `MC_CMD_SENSOR_INFO_ENTRY_TYPEDEF` threshold pairs.
- `MC_CMD_READ_SENSORS` (`0x42`) reads fixed sensor values into a DMA buffer or special response path. EXT variants add a buffer length and an engineering-sensor flag. Sensor value entries contain 16-bit value, 8-bit state, and 8-bit sensor type.
- `MC_CMD_DYNAMIC_SENSORS_LIMITS`, `DESCRIPTION`, and `READING` define Riverhead/SPHINX-backed dynamic sensor structures with handles, names, type/unit, threshold limits, state, and value.
- `MC_CMD_DYNAMIC_SENSORS_LIST`, `GET_DESCRIPTIONS`, and `GET_READINGS` (`0x66`-`0x68`) replace fixed sensor reads on systems with the `DYNAMIC_SENSORS` capability. The list response carries a persistent generation count and sensor handle set; descriptions/readings silently drop stale handles during sensor table changes.

### Newer network-port handle APIs

- `MC_CMD_GET_ASSIGNED_PORT_HANDLE` (`0x1e2`) returns the port handle assigned to the client, or `ENOENT`.
- `NET_PORT_HANDLE_DESC` defines a 53-byte port descriptor with handle, port type (`PHYSICAL`, `VIRTUAL`, `MPORT`), zombie flag, entry source (`PRESENT`, `ADDED`, `DELETED`), and a 40-byte ASCII label.
- `MC_CMD_ENUM_PORTS` (`0x1e5`) returns a clear-on-read list of `NET_PORT_HANDLE_DESC` entries and a `MORE` flag. The response provides `SIZEOF_NET_PORT_HANDLE_DESC` as the entry stride so future firmware can extend the descriptor.
- `MC_CMD_GET_TRANSCEIVER_PROPERTIES` (`0x1e6`) returns interpreted module/fixed-transceiver information: technology ability mask, preferred FEC mask, SFF-8042 code, medium, media subtype, vendor name, part number, serial number, and module-change sequence number.
- `MC_CMD_GET_FIXED_PORT_PROPERTIES` (`0x1e7`) returns fixed MAC/PHY properties excluding inserted modules: current abilities, lane count, loopback masks, MDI cage/lane mapping, and max frame length. V2 adds a 64-bit loopback mask to replace the original 8-bit field.
- `MC_CMD_GET_MODULE_DATA` (`0x1e8`) returns raw module EEPROM data. V2 replaces the awkward unaligned 7-bit `DEVADDR` with an aligned 8-bit `ADDRESSING` container carrying `MODULE_ADDR`.
- `EVB_PORT_ID` defines legacy EVB identifiers for assigned port and MAC0-MAC3.

## Control Flow And State Model

This chunk has declarative protocol layout only. The operational flow is implied by command sequencing:

- Link configuration flow: callers obtain or select a port (`MC_CMD_GET_ASSIGNED_PORT_HANDLE`, `MC_CMD_ENUM_PORTS`, or MAE selector), inspect capabilities/state (`MC_CMD_LINK_STATE`, `MC_CMD_GET_FIXED_PORT_PROPERTIES`, `MC_CMD_GET_TRANSCEIVER_PROPERTIES`), then apply settings through `MC_CMD_LINK_CTRL` or legacy `MC_CMD_SET_LINK`. Module-change sequence fields guard against racing a module swap; `IGNORE_MODULE_SEQ`/ignore bits bypass that protection.
- MAC configuration flow: callers set selected fields using `MC_CMD_MAC_CTRL` or legacy `MC_CMD_SET_MAC`, then read back `MC_CMD_MAC_STATE` or legacy `MC_CMD_GET_LINK` for negotiated flow control and fault state.
- Statistics flow: legacy paths use fixed stat enum indices and optional generation markers; newer paths first query `MC_CMD_MAC_STATISTICS_DESCRIPTOR`, size and zero a DMA buffer, then request `MC_CMD_MAC_STATISTICS`/`MC_CMD_GET_NETPORT_STATISTICS`. Generation start/end markers must be compared when copying DMA data.
- NVRAM update flow: discover partition types/info, call `NVRAM_UPDATE_START`, then `READ`/`ERASE`/`WRITE`, then `NVRAM_UPDATE_FINISH`. V2/V3 finish can run verification in the background and report pending/success/failure result codes. A/B partition reads can select current or backup targets while the write lock is held.
- Sensor flow: fixed sensors use `SENSOR_INFO` to enumerate thresholds and `READ_SENSORS` for values. Dynamic sensors use `DYNAMIC_SENSORS_LIST` to cache handles with a generation count, then fetch descriptions/readings; a dynamic-sensors-change event invalidates cached generation.
- Event flow: port link/module events are opt-in per port using net-port event mask commands, and masks reset to disabled after control-interface resets.

## Dependencies And Cross-References

- Many fields reference definitions outside this chunk:
  - `AN_TYPE` and `FEC_TYPE` are defined just before this chunk.
  - Older link capability bit definitions come from `MC_CMD_GET_PHY_CFG_OUT/SUPPORTED_CAP` in earlier lines.
  - `MAE_LINK_ENDPOINT_SELECTOR` and `MAE_MPORT_SELECTOR` are defined later in the file; this chunk embeds their offsets for several V2/V3 target fields.
  - `SRIOV_CTG_*` privilege category constants are defined elsewhere in the header.
  - Event names such as `SENSOREVT`, `CODE_DYNAMIC_SENSORS_CHANGE`, `PORT_LINKCHANGE`, and `PORT_MODULECHANGE` are referenced semantically but their event payload definitions are outside this range.
  - Firmware/board concepts such as SPHINX `sensor_query`, TSA binding, MUM/SUC/NMC, SFF-8472/CMIS, and `mc_flash_layout.h` are external contracts.
- The newer port-handle commands depend on the `PORT_HANDLE` returned by `MC_CMD_GET_ASSIGNED_PORT_HANDLE`/`MC_CMD_ENUM_PORTS`, while older commands often address the implicit assigned port or use `EVB_PORT_ID`/MAE selector forms.
- NVRAM partition type aliases intentionally share values, for example `NVRAM_PARTITION_TYPE_NMC_FIRMWARE` with `MC_FIRMWARE`, `FACTORY_CONFIG` with `STATIC_CONFIG`, `USER_CONFIG` with `DYNAMIC_CONFIG`, and several log/config aliases.

## Risks And Edge Cases

- This file is a protocol ABI. Any change to offsets, lengths, enum values, bit positions, or variable-length formulas can break firmware compatibility.
- Bitmask domains differ: some enums are bit indices (`enum property: bitshift`), some are literal bitmasks, and some are direct values. Mixing these semantics can produce invalid commands.
- Link state fields can be non-intuitive: speed may be non-zero while link is down; configured technology may not equal negotiated outcome; advertised, supported, and link-partner ability blocks use fixed-size substructures.
- Module-change sequence checks are important race protection around hotplug. Ignoring them can apply stale link settings to a newly inserted module.
- Several variable-length payloads expose both MCDI v1 and MCDI2 maxima. Callers must size buffers according to the negotiated transport and validate returned lengths.
- DMA statistics require zero-initialized buffers and generation-marker validation. Copying while firmware updates the buffer can produce inconsistent counters.
- `MC_CMD_WORKAROUND` returning `EINVAL` for unknown workaround IDs is documented as non-fatal; treating it as a hard failure may break older firmware.
- Wake filter structured/simple mode and type-specific payload lengths differ significantly; using the generic 192-byte layout for all cases without respecting type-specific length can expose uninitialized bytes or malformed requests.
- NVRAM update finish can hold firmware-side locks while secure verification runs. Background/poll/pending handling must avoid assuming immediate unlock or success.
- Dynamic sensor handles can become stale during generation changes; description/reading commands may drop invalid handles rather than returning a one-to-one response.
- Newer `NET_PORT_HANDLE_DESC` entries must be walked using the returned stride, not the current compile-time `NET_PORT_HANDLE_DESC_LEN`, because firmware may extend the structure.
- `GET_NETPORT_STATISTICS_IN_PERIOD_MS` has a different bit placement/width from `MAC_STATISTICS_IN_PERIOD_MS`; shared helper code must account for that.

## Unresolved Cross-Chunk References

- The beginning of this chunk is a continuation of `MC_CMD_ETH_TECH`; earlier technology values and the start of the structure are in the previous chunk.
- `AN_TYPE`, `FEC_TYPE`, legacy PHY capability masks, privilege category constants, event payloads, and MAE selector canonical definitions are outside this range.
- `NVRAM_PARTITION_TYPE` continues after line 10731; this chunk ends at `NVRAM_PARTITION_TYPE_BUNDLE_LOG`, so later partition IDs and the end of the structure must be resolved in the next chunk.
- Driver-side users of these macros are not in this file slice. Behavioral validation requires checking callers that compose MCDI buffers, allocate DMA buffers, decode stats, and handle link/module/sensor events.


### chunk_5f0116307b43_0003 lines 10732-15424

# Chunk Research: chunk_5f0116307b43_0003

Source path: `sources/linux/drivers/net/ethernet/sfc/mcdi_pcol.h`
Line range: 10732-15424

## Scope

This chunk is a generated MCDI protocol-definition section. It exports C preprocessor constants for Solarflare/SFC firmware command IDs, privilege categories, request and response lengths, byte offsets, bit positions, widths, enum values, and variable-length array helpers. It contains no executable C functions; its "APIs" are the ABI macros consumed by driver code that constructs and decodes MCDI messages.

The chunk starts in the NVRAM partition type enum tail, then defines several small shared structures, then covers queue initialization/teardown commands, filter operations, parser-dispatcher queries, VI and SR-IOV resource commands, PIO buffer commands, VI TLP processing commands, and the beginning-to-middle of the `MC_CMD_GET_CAPABILITIES` response family. The chunk ends inside `MC_CMD_GET_CAPABILITIES_V5_OUT`, so the V5 capabilities response is incomplete in this chunk.

## APIs And Protocol Surfaces

### Shared Structure And Enum Macros

- NVRAM partition type constants at the start of the chunk cover SUC/SoC flash, update, auto-routing, bootloader, reserved, recovery map/FPT, and real partition map/FPT aliases. These are tail definitions from a larger enum that begins in an earlier chunk.
- `LICENSED_APP_ID` is a 4-byte bitmask-style structure defining licensed application IDs such as Onload, PTP, SolarCapture variants, SolarSecure, TCP Direct, low latency, and dashboard/trading analytics features.
- `LICENSED_V3_FEATURES` is an 8-byte licensed firmware feature mask with low/high 32-bit accessors and one-bit capabilities for RX cut-through, PIO, EVQ timer, clock, RX/TX timestamps, RX/TX sniffing, proxy filter operations, and event cut-through.
- `TX_TIMESTAMP_EVENT` is a 6-byte event payload layout with low/high 16-bit timestamp data and an 8-bit TX event type. It distinguishes ordinary completions, CTPIO completions/timestamps, and normal TX timestamp low/high halves.
- `RSS_MODE` is a 1-byte structure whose low 4 bits select RSS hash fields: source address, destination address, source port, and destination port.

### Event Queue Commands

- `MC_CMD_INIT_EVQ` (`0x80`, `SRIOV_CTG_GENERAL`) sets up an event queue backed by one or more 4 KiB host memory pages.
- `MC_CMD_INIT_EVQ_IN` is variable-length: `36 + 8 * num`, with 1-64 DMA addresses. It includes queue size, function-local instance, timer load/reload, flags, timer mode, target EVQ or IRQ union at offset 24, counter mode, counter threshold, and 64-bit page addresses.
- `MC_CMD_INIT_EVQ_V2_IN` keeps the same base layout and adds flag-type policy bits (`MANUAL`, `LOW_LATENCY`, `THROUGHPUT`, `AUTO`) plus `EXT_WIDTH`. The comments state firmware may override selected flags based on licenses and firmware variant.
- `MC_CMD_INIT_EVQ_V3_IN` is fixed length 556 and extends V2 with RX and TX merge timeout fields at offsets 548 and 552. These fields are ignored unless the corresponding RX/TX merge flags are set.
- `MC_CMD_INIT_EVQ_OUT` returns only an IRQ number when interrupting was requested. V2/V3 outputs return IRQ plus actual card-applied flags for cut-through, RX merge, TX merge, and forced RXQ event merging.
- `MC_CMD_FINI_EVQ` (`0x83`) tears down an event queue by instance. The comment requires all DMAQs or EVQs pointing at it to be torn down first, or firmware fails with `EBUSY`.

### Receive Queue Commands

- `MC_CMD_INIT_RXQ` (`0x81`, `SRIOV_CTG_GENERAL`) sets up a receive queue backed by 4 KiB host memory pages.
- Legacy `MC_CMD_INIT_RXQ_IN` is variable-length: `28 + 8 * num`, with 1-28 DMA addresses for MCDI v1 and up to 124 for MCDI2. It includes size, target EVQ, event label, instance, flags, owner ID, port ID, and DMA page addresses.
- `MC_CMD_INIT_RXQ_EXT_IN` is fixed length 544 and adds extended RX flags and modes. Important fields include `DMA_MODE` (`SINGLE_PACKET`, `PACKED_STREAM`, `EQUAL_STRIDE_SUPER_BUFFER`), snapshot mode/length, packed stream buffer size, outer class reporting, forced event merging, no continuation events, and event suppression. It permits zero DMA addresses and up to 64 addresses.
- `MC_CMD_INIT_RXQ_V3_IN` extends the RXQ request to 560 bytes with equal-stride super-buffer parameters: packet buffers per bucket, max DMA length, packet stride, and head-of-line block timeout.
- `MC_CMD_INIT_RXQ_V4_IN` extends to 564 bytes for QDMA/Riverhead with `BUFFER_SIZE_BYTES` overlaid on the V4 data field. Comments describe current Riverhead buffer-size limits and required zero value on non-QDMA platforms.
- `MC_CMD_INIT_RXQ_V5_IN` extends to 568 bytes with `RX_PREFIX_ID`, obtained via `MC_CMD_GET_RX_PREFIX_ID`, to request non-default packet prefix formats.
- RXQ init outputs for legacy, EXT, V3, V4, and V5 are all zero-length responses.
- `MC_CMD_FINI_RXQ` (`0x84`) tears down a receive queue by instance.

### Transmit Queue Commands

- `MC_CMD_INIT_TXQ` (`0x82`, `SRIOV_CTG_GENERAL`) sets up a transmit queue.
- Legacy `MC_CMD_INIT_TXQ_IN` is variable-length: `28 + 8 * num`, with 1-28 DMA addresses for MCDI v1 and up to 124 for MCDI2. It includes size, target EVQ, event label, instance, flags, owner ID, port ID, and DMA page addresses.
- TX flags cover buffer mode, IP/TCP checksum disable, TCP/UDP-only behavior, CRC mode, timestamping, pacer bypass, and inner IP/TCP checksum enable.
- `MC_CMD_INIT_TXQ_EXT_IN` is fixed length 544 and adds TSOV2, CTPIO, CTPIO threshold, M2M D2C, descriptor proxy, absolute target EVQ selection, and Qbb flow-control fields. It permits zero DMA addresses and up to 64 addresses.
- `MC_CMD_INIT_TXQ_OUT` is zero-length.
- `MC_CMD_FINI_TXQ` (`0x85`) tears down a transmit queue by instance.

### Event Injection And Proxying

- `MC_CMD_DRIVER_EVENT` (`0x86`) generates a 64-bit driver-supplied event on a target EVQ belonging to the issuing function. The request carries EVQ handle and low/high halves of event data; response is zero-length.
- `MC_CMD_PROXY_CMD` (`0x5b`, `SRIOV_CTG_ADMIN`) proxies an arbitrary MCDI command for another function subject to security rules. The request target packs PF and VF fields, with `VF_NULL` as `0xffff`. The proxied command follows immediately after the proxy header in the host buffer or UART stream.

### Filter Operations

- `MC_CMD_FILTER_OP` (`0x8a`, `SRIOV_CTG_GENERAL`) is a multiplexed filter command.
- Base `MC_CMD_FILTER_OP_IN` is 108 bytes. It supports insert, remove, subscribe, unsubscribe, and replace operations. Inputs include an opaque handle for removal/unsubscription, port ID, match-fields bitmask, RX destination, RX queue, RX mode, RX context, TX domain/destination, and outer packet match fields for MACs, ports, EtherType, VLAN tags, IP protocol, firmware-defined fields, and 16-byte source/destination IP values.
- Base match flags include source/destination IP, source/destination MAC, source/destination port, EtherType, inner/outer VLAN, IP protocol, firmware-defined registers, unknown IPv4 multicast, unknown multicast, and unknown unicast.
- RX destinations include drop, host, MC, and TXDP loopback destinations. RX modes include simple queue delivery, RSS, dot1p mapping, and a test-only never-match mode.
- `MC_CMD_FILTER_OP_EXT_IN` is 172 bytes and extends filtering for VXLAN/NVGRE/Geneve-style encapsulated traffic on Medford. It adds `VNI_OR_VSID`, inner-frame match bits and inner-frame fields, plus VNI/VSID type selectors.
- `MC_CMD_FILTER_OP_V3_IN` is 180 bytes and extends the EXT layout for EF100 and DPDK rte_flow use. It carries inner-frame fields plus `MATCH_ACTION_FLAGS` / deprecated overlapping `MATCH_ACTION` at offset 172 and `MATCH_MARK_VALUE` at offset 176.
- The action flag logic can set or bitwise-OR a user flag and user mark; it also supports VLAN stripping. Deprecated `MATCH_ACTION` values include none, FLAG, and MARK. Comments state unsupported actions can fail with `ENOTSUP`, and too-large mark values fail with `EINVAL` relative to a capability maximum.
- `MC_CMD_FILTER_OP_OUT` and `MC_CMD_FILTER_OP_EXT_OUT` both return the operation and an opaque 64-bit filter handle. The all-ones handle is guaranteed invalid.

### Parser-Dispatcher Discovery

- `MC_CMD_GET_PARSER_DISP_INFO` (`0xe4`, `SRIOV_CTG_GENERAL`) discovers parser-dispatcher properties.
- Input operation values request supported RX matches, insertion restrictions, Medford-only SolarSecure security rule info, supported encapsulated RX matches, supported VNIC encapsulation rule matches, supported VNIC encapsulation types, and supported low-latency RX matches.
- The generic output returns an operation echo, count, and variable-length sorted supported-match array.
- Restriction output returns a filter insertion restriction bitfield, currently including destination-IP multicast-only.
- Security-rule info output returns a provisional Medford-only rules version plus subnet-map and port-range map dimensions and valid ID ranges.
- VNIC encapsulation match output returns supported match flags for `MC_CMD_VNIC_ENCAP_RULE_ADD`.
- Supported VNIC encapsulation types output reports VXLAN, NVGRE, Geneve, and L2GRE bit support.

### Port, VI, SR-IOV, PIO, And TLP Commands

- `MC_CMD_GET_PORT_ASSIGNMENT` (`0xb8`) returns the current PCI function's network port assignment, with `NULL_PORT` (`0xffffffff`) for no assigned port.
- `MC_CMD_ALLOC_VIS` (`0x8b`) allocates a requested min/max count of VIs. Legacy output returns VI count and absolute VI base; EXT output also returns `VI_SHIFT`.
- `MC_CMD_FREE_VIS` (`0x8c`) frees all VIs for the function. The comment says linked PIO buffers are unlinked but not freed.
- `MC_CMD_GET_SRIOV_CFG` (`0xba`) returns current VF count, max VF count, enabled flag, VF RID offset, and VF stride for the PF.
- `MC_CMD_ALLOC_PIOBUF` (`0x8f`, `SRIOV_CTG_ONLOAD`) allocates a push I/O buffer and returns a handle.
- `MC_CMD_FREE_PIOBUF` (`0x90`, `SRIOV_CTG_ONLOAD`) frees a push I/O buffer by handle.
- `MC_CMD_GET_VI_TLP_PROCESSING` (`0xb0`) returns TLP steering/ordering settings for a queue handle. V2 output packs TPH tags, relaxed ordering, packet-data relaxed ordering alias, ID-based ordering, no-snoop, TPH enable, and sync-data relaxed ordering bits.
- `MC_CMD_SET_VI_TLP_PROCESSING` (`0xb1`) sets the same data for a queue handle. Comments require DMA privilege and current VI ownership/ancestry; low-latency queues require this after allocation but before initialization because TLP options are fixed once a queue is initialized.

### Capabilities Query

- `MC_CMD_GET_CAPABILITIES` (`0xbe`, `SRIOV_CTG_GENERAL`) reports inherent device capabilities, distinct from current NVRAM configuration.
- The base input is zero-length. The base output is 20 bytes and includes `FLAGS1`, RX/TX DPCPU firmware IDs, RX/TX parser-dispatcher firmware version/type fields, hardware capabilities, and licensed capabilities.
- `FLAGS1` appears consistently across base and V2-V5 layouts in this chunk, with bits for vport reconfigure, TX striping, vadaptor query, EVB port VLAN restriction, preboot attach, RX forced event merging, enhanced MAC setting, unknown unicast filter multi-recipient behavior, MAC-setting while filters are installed, TX MAC security filtering, additional RSS modes, QBB, RX packed stream variants, limited RSS, FCS inclusion, VLAN insertion/stripping, TSO, RX prefix lengths, RX timestamp/batching, multicast filter chaining, PM/RXDP counters, scatter disable, multicast UDP loopback, EVB, and VXLAN/NVGRE.
- RX/TX DPCPU and RXPD/TXPD firmware enum sets include standard, low-latency, packed-stream/high-packet-rate, rules-engine, DPDK, BIST, development/test images, and custom/prototype variants. Some enum numeric values are intentionally reused as deprecated or platform-specific aliases.
- `MC_CMD_GET_CAPABILITIES_V2_OUT` is 72 bytes and adds `FLAGS2`, TSOv2 context count, PF-to-port assignment array, VF count per PF array, VI count per port, RX/TX descriptor cache sizes, PIO buffer count, and PIO buffer size.
- `FLAGS2` includes TX TSO v2 and encapsulated TSO v2, EVQ timer control, event/RX cut-through, TX VFIFO ULL mode, 40G TX size-bin stats, INIT_EVQ type/V2 support aliases, TX MAC timestamping, TX timestamping, RX/TX sniff, NVRAM verify-result reporting, MCDI background and doorbell return, CTPIO, TSA support/bound, adapter authentication, filter action flag/mark, equal-stride super-buffer and deprecated equal-stride packed-stream aliases, L3XUDP support, no-TX-checksum subvariant, VI spreading, RXDP head-of-line blocking idle support, init-RXQ no-continuation-event support, init-RXQ buffer-size support, bundle update support, TSOv3, dynamic sensors, and NVRAM update poll-verify result.
- `MC_CMD_GET_CAPABILITIES_V3_OUT` is 76 bytes and adds VI window mode and VFIFO stuffing capacity fields.
- `MC_CMD_GET_CAPABILITIES_V4_OUT` is 78 bytes and adds `MAC_STATS_NUM_STATS`, the number of MAC statistics entries including the final generation-end entry. Comments warn that MAC stats DMA buffers shorter than this count times 8 bytes return truncated arrays.
- `MC_CMD_GET_CAPABILITIES_V5_OUT` begins at line 15161 and is declared as 84 bytes. In this chunk, only its repeated `FLAGS1`, firmware IDs/version fields, hardware/license capability fields, and the first four `FLAGS2` bits (`TX_TSO_V2`, `TX_TSO_V2_ENCAP`, `EVQ_TIMER_CTRL`, `EVENT_CUT_THROUGH`) are visible before the chunk ends.

## Control Flow And Lifecycles

Although this header has no runtime control flow, the comments define expected command sequencing:

- VI allocation precedes queue creation: `MC_CMD_ALLOC_VIS` gives a VI count/base, and INIT_EVQ/INIT_RXQ/INIT_TXQ use function-local queue instances that must belong to the current VI user.
- Event queues are foundational: RXQ and TXQ target an EVQ created by `MC_CMD_INIT_EVQ`, while `MC_CMD_DRIVER_EVENT` injects events into an existing EVQ.
- Queue teardown has dependency order: RXQs/TXQs and any dependent EVQs must be torn down before their target EVQ can be destroyed, otherwise `MC_CMD_FINI_EVQ` can fail with `EBUSY`.
- Low-latency TLP overrides must be set before queue initialization. `MC_CMD_SET_VI_TLP_PROCESSING` comments state low-latency queues require setting TLP processing after allocation and before queue init; values are fixed after initialization.
- Filter lifecycle is insert/subscribe to obtain a handle, then remove/unsubscribe/replace using that opaque handle. Replace can change the handle, so callers must use the response handle rather than assuming handle stability.
- Parser-dispatcher discovery is a prerequisite for portable filter construction: supported match sets and restrictions decide which `MC_CMD_FILTER_OP` match fields are valid.
- Capability discovery gates later commands and fields. Examples visible in this chunk include event queue type support, event merge behavior, CTPIO, TSO variants, equal-stride RX modes, filter action marks, RXQ buffer-size support, MAC stats sizing, and VI window mode.

## State And Data Ownership

- This chunk models firmware-managed state rather than driver-owned C objects. The driver passes encoded command buffers and receives firmware responses.
- Queue state includes EVQ/RXQ/TXQ instances, backing DMA page lists, event labels, target EVQs, timer and merge settings, RX/TX behavior flags, owner IDs, port IDs, and queue-specific QDMA/RX-prefix metadata.
- Resource state includes allocated VIs, PIO buffer handles, SR-IOV VF topology, port assignment, and per-VI TLP processing overrides.
- Filter state is identified by opaque 64-bit handles. The host must not infer handle structure; all-ones is reserved invalid.
- Capability state is snapshot data returned by firmware. Several comments require length checks before reading newer fields because older firmware may return shorter capability responses.
- Several fields are unions or aliases: EVQ target/IRQ at offset 24, RXQ V4/V5 `V4_DATA` and `BUFFER_SIZE_BYTES` at offset 560, TX/RX firmware type aliases, equal-stride super-buffer and deprecated equal-stride packed-stream aliases, and filter action flags overlapping deprecated match action.

## Dependencies And External References

- The macros depend on MCDI packing conventions defined elsewhere in the file and driver tree: `_OFST`, `_LEN`, `_LBN`, `_WIDTH`, `_NUM`, `_MINNUM`, `_MAXNUM`, and `*_LEN(num)` are consumed by message packing/unpacking helpers.
- Privilege categories such as `SRIOV_CTG_GENERAL`, `SRIOV_CTG_ADMIN`, and `SRIOV_CTG_ONLOAD` are defined outside this chunk.
- Queue ownership comments refer to `MC_CMD_SET_VI_USER`, which is outside this chunk.
- RX/TX queue and filter fields refer to V-adaptors, RSS contexts, dot1p mappings, low-latency queues, and queue handles allocated or described by other commands (`MC_CMD_RSS_CONTEXT_ALLOC`, `MC_CMD_DOT1P_MAPPING_ALLOC`, `MC_CMD_ALLOC_LL_QUEUES`).
- RX prefix selection refers to `MC_CMD_GET_RX_PREFIX_ID`, outside this chunk.
- VNIC encapsulation discovery refers to `MC_CMD_VNIC_ENCAP_RULE_ADD`, outside this chunk.
- Filter action mark limits refer to `MC_CMD_GET_CAPABILITIES_V5/FILTER_ACTION_MARK_MAX`, but that field is not visible in this chunk because V5 capabilities continues past line 15424.
- Comments reference firmware/platform documents such as SF-119419-TC, SF-114946-SW, SF-115995-SW, and SF-119495-PD, plus platform names Huntington, Medford, Medford2, EF100, Riverhead, and X4.

## Risks And Edge Cases

- ABI drift risk is high because the definitions are fixed offsets and lengths shared with firmware. Any manual change to offsets, lengths, enum values, or aliases can break command encoding.
- Variable-length message helpers require strict bounds checks. Legacy queue init permits different maximum DMA address counts under MCDI2, and callers must choose the right max for the transport.
- Capability response parsing must check response length before reading newer fields. Comments explicitly mark `FLAGS2` and TSOv2 context fields as absent on older firmware.
- Several features are firmware-variant or license dependent. EVQ V2/V3 flag type modes allow firmware override based on licenses/variants; RX equal-stride mode is documented as DPDK-only; filter actions can fail with `ENOTSUP`; mark values can fail with `EINVAL`.
- Queue initialization fields have mode-dependent validity. RX snapshot length, equal-stride parameters, event merge timeouts, QDMA buffer size, RX prefix ID, packed-stream constraints, and target EVQ equality constraints are ignored or invalid unless matching flags/modes are selected.
- Teardown ordering matters. Destroying an EVQ before dependent RXQs/TXQs/EVQs can return `EBUSY`.
- Opaque handles must remain opaque. Filter handles and PIO buffer handles should not be decoded by host code.
- Alias fields can lead to double interpretation if callers do not respect comments: `EQUAL_STRIDE_PACKED_STREAM` is deprecated aliasing equal-stride super-buffer, RX/TX parser-dispatcher firmware enum values have deprecated aliases, and `MATCH_ACTION` overlaps `MATCH_ACTION_FLAGS`.
- The chunk begins and ends in the middle of larger definitions. NVRAM partition enum context is incomplete at the start, and `MC_CMD_GET_CAPABILITIES_V5_OUT` is incomplete at the end.

## Unresolved Cross-Chunk References

- Earlier chunks are needed for the full `NVRAM_PARTITION_TYPE` enum, common MCDI structures, field-packing conventions, error codes such as `EINVAL`/`ENOTSUP`/`EBUSY`, and privilege category definitions.
- Earlier/later chunks are needed to map where Linux driver code uses these macros, especially queue setup, filter management, capabilities probing, PIO, and VI allocation paths.
- Later chunks are needed to finish `MC_CMD_GET_CAPABILITIES_V5_OUT`, including any fields after `EVENT_CUT_THROUGH` and the referenced `FILTER_ACTION_MARK_MAX`.
- Later chunks are needed for commands referenced but not defined here: `MC_CMD_GET_RX_PREFIX_ID`, `MC_CMD_VNIC_ENCAP_RULE_ADD`, `MC_CMD_ALLOC_LL_QUEUES`, and any newer capability response versions beyond V5.
- External firmware documentation would be needed to validate semantics for platform-specific modes (Medford-only encapsulated filtering, Riverhead QDMA buffer sizes, DPDK datapath equal-stride mode, and X4 queue-handle behavior) beyond what these comments expose.


### chunk_12c040c90126_0004 lines 15425-19483

# Chunk Research: chunk_12c040c90126_0004

Source: `sources/linux/drivers/net/ethernet/sfc/mcdi_pcol.h`  
Line range: 15425-19483

## Scope

This chunk is part of the generated Solarflare/SFC MCDI protocol header. It starts in the middle of `MC_CMD_GET_CAPABILITIES_V5_OUT`, then defines the complete versioned output layouts for `MC_CMD_GET_CAPABILITIES_V6_OUT` through `MC_CMD_GET_CAPABILITIES_V12_OUT`, and ends at the beginning of the `MC_CMD_V2_EXTN` extended-command encapsulation header.

The file content in this range is declarative protocol ABI data: C preprocessor constants for command IDs, message lengths, field byte offsets, field lengths, bit positions, bit widths, and enum values. There are no executable functions, branches, loops, or mutable C objects in this chunk.

## APIs And Wire Layouts

### `MC_CMD_GET_CAPABILITIES_V5_OUT` tail

The chunk begins inside the `FLAGS2` bitfield and fixed tail of `MC_CMD_GET_CAPABILITIES_V5_OUT`. Visible definitions cover:

- `FLAGS2` capability bits at byte offset 20, including TSO v2/v3, encapsulated TSO v2, EVQ timer control, cut-through event/RX, TX VFIFO ULL mode, MAC stats 40G TX size bins, init EVQ variants, TX/RX timestamp and sniff support, NVRAM verify-result reporting/polling, MCDI background/doorbell-return support, CTPIO, TSA support/bound state, adapter authentication, filter action flag/mark, equal-stride super-buffer/packed-stream aliasing, L3XUDP support, no-TX-checksum firmware subvariant, VI spreading, RXDP HLB idle, RXQ creation options, bundle update, and dynamic sensors.
- Fixed response fields after `FLAGS2`: `TX_TSO_V2_N_CONTEXTS`, `PFS_TO_PORTS_ASSIGNMENT[16]`, `NUM_VFS_PER_PF[16]`, `NUM_VIS_PER_PORT[4]`, descriptor cache sizes, PIO buffer counts/sizes, `VI_WINDOW_MODE`, VFIFO stuffing limits, `MAC_STATS_NUM_STATS`, and `FILTER_ACTION_MARK_MAX`.
- PF mapping special values: `ACCESS_NOT_PERMITTED` (`0xff`), `PF_NOT_PRESENT` (`0xfe`), `PF_NOT_ASSIGNED` (`0xfd`), and `INCOMPATIBLE_ASSIGNMENT` (`0xfc`).
- `VI_WINDOW_MODE` enum values: 8K, 16K, and 64K VI windows. The comments state CTPIO is not mapped in 8K mode and is at offset 12K in 16K/64K modes.

The V5 layout is already in progress before this chunk, so its length and first-word fields are cross-chunk dependencies.

### `MC_CMD_GET_CAPABILITIES_V6_OUT`

`MC_CMD_GET_CAPABILITIES_V6_OUT_LEN` is 148 bytes. It repeats the earlier capabilities schema with:

- `FLAGS1` at offset 0: virtual port, TX striping, vAdaptor, EVB, preboot attach, RX event merging, enhanced MAC, MAC security, RSS modes, QBB, packed stream, VLAN insertion/stripping, TSO, RX prefix options, timestamping, batching, multicast filter chaining, PM/RXDP counters, scatter disable, loopback, EVB, and VXLAN/NVGRE.
- RX and TX DPCPU firmware ID fields at offsets 4 and 6, with standard, low-latency, packed-stream, rules-engine, DPDK, BIST, and test firmware enum values.
- RXPD/TXPD firmware version words at offsets 8 and 10, split into 12-bit revision and 4-bit type.
- RXPD/TXPD firmware type enums including reserved, first-packet, telemetry, Siena-compatible, full-featured/vswitch alias, low-latency, layer2 performance, rules engine, L3XUDP, DPDK, and GUE/test encapsulation variants.
- Hardware and license capability words at offsets 12 and 16.
- `FLAGS2` at offset 20 and the same fixed fields as V5.
- New V6 tail: `GUARANTEED_RX_BUFFER_SIZES[16]` at offset 84, each 4 bytes. Comments tie this to `INIT_RXQ_WITH_BUFFER_SIZE` and state that an empty list means no concurrent buffer-size limitations.

### `MC_CMD_GET_CAPABILITIES_V7_OUT`

`MC_CMD_GET_CAPABILITIES_V7_OUT_LEN` is 152 bytes. It carries forward V6 fields and adds `FLAGS3` at offset 148. The visible `FLAGS3` bits are:

- `WOL_ETHERWAKE`
- `RSS_EVEN_SPREADING`
- `RSS_SELECTABLE_TABLE_SIZE`
- `MAE_SUPPORTED`
- `VDPA_SUPPORTED`
- `RX_VLAN_STRIPPING_PER_ENCAP_RULE`
- `EXTENDED_WIDTH_EVQS_SUPPORTED`
- `UNSOL_EV_CREDIT_SUPPORTED`
- `ENCAPSULATED_MCDI_SUPPORTED`
- `EXTERNAL_MAE_SUPPORTED`
- `NVRAM_UPDATE_ABORT_SUPPORTED`
- `MAE_ACTION_SET_ALLOC_V2_SUPPORTED`
- `RSS_STEER_ON_OUTER_SUPPORTED`
- `MAE_ACTION_SET_ALLOC_V3_SUPPORTED`
- `DYNAMIC_MPORT_JOURNAL`
- `CLIENT_CMD_VF_PROXY`
- `LL_RX_EVENT_SUPPRESSION_SUPPORTED`
- `CXL_CONFIG_ENABLE`

Comments state this third flag word is absent on older firmware and callers must check response length before reading it.

### `MC_CMD_GET_CAPABILITIES_V8_OUT`

`MC_CMD_GET_CAPABILITIES_V8_OUT_LEN` is 160 bytes. It carries forward V7 and adds `TEST_RESERVED` at offset 152, length 8, split into low/high 32-bit halves with bitbase labels 1216 and 1248.

The comments explicitly mark this as test-specific capability communication for host-side test software and say production drivers should treat it as opaque.

### `MC_CMD_GET_CAPABILITIES_V9_OUT`

`MC_CMD_GET_CAPABILITIES_V9_OUT_LEN` is 184 bytes. It carries forward V8 and adds RSS resource sizing fields:

- `RSS_MIN_INDIRECTION_TABLE_SIZE` at offset 160.
- `RSS_MAX_INDIRECTION_TABLE_SIZE` at offset 164.
- `RSS_MAX_INDIRECTION_QUEUES` at offset 168 for exclusive mode.
- `RSS_MAX_EVEN_SPREADING_QUEUES` at offset 172.
- `RSS_NUM_CONTEXTS` at offset 176.
- `RSS_TABLE_POOL_SIZE` at offset 180.

The comments define constraints that consumers need to enforce or expose: indirection table sizes must be powers of two, exclusive mode has configurable table and key, even-spreading mode has no indirection table but does have configurable key, and table-backed contexts also depend on common pool availability.

### `MC_CMD_GET_CAPABILITIES_V10_OUT`

`MC_CMD_GET_CAPABILITIES_V10_OUT_LEN` is 192 bytes. It carries forward V9 and adds queue-size capability bitmaps:

- `SUPPORTED_QUEUE_SIZES` at offset 184: bit `N` means queue size `2**N` is valid, but availability can still fail because only a limited number of different queue sizes may coexist.
- `GUARANTEED_QUEUE_SIZES` at offset 188: same bitmap format, but queue creation with these sizes should not fail due to requested-size unavailability.

### `MC_CMD_GET_CAPABILITIES_V11_OUT`

`MC_CMD_GET_CAPABILITIES_V11_OUT_LEN` is 196 bytes. It carries forward V10 and adds:

- `INDIRECT_MAP_INDEX_COUNT` at offset 192, length 4, described as the number of available indirect memory maps.

### `MC_CMD_GET_CAPABILITIES_V12_OUT`

`MC_CMD_GET_CAPABILITIES_V12_OUT_LEN` is 204 bytes. It carries forward V11 and adds:

- `NUM_VIS_PER_PORT2[4]` at offset 196, element length 2. This provides VI counts for external ports 4-7; ports 0-3 remain in `NUM_VIS_PER_PORT`.

The comments on earlier `NUM_VIS_PER_PORT` fields also point to this V12 tail for devices with more than four ports.

### `MC_CMD_V2_EXTN`

The chunk begins the next command section:

- `MC_CMD_V2_EXTN` command ID is `0x7f`.
- `MC_CMD_V2_EXTN_IN_LEN` is 4 bytes.
- The 32-bit input header is split into:
  - `EXTENDED_CMD`, bits 0-14.
  - `UNUSED`, bit 15.
  - `ACTUAL_LEN`, bits 16-25, described as the actual length of the encapsulated command, not present in the v1 header.
  - `UNUSED2`, bits 26-27.
  - `MESSAGE_TYPE`, bits 28-31.
- Visible message type enum values are `MCDI_MESSAGE_TYPE_MC` (`0x0`) and `MCDI_MESSAGE_TYPE_TSA` (`0x1`).

The chunk ends inside the comment for the next message type, platform management. The corresponding `PLATFORM` enum value is not within this line range.

## Control Flow

There is no runtime control flow in this chunk. The effective control flow is imposed by MCDI clients parsing firmware responses:

- Callers issue `MC_CMD_GET_CAPABILITIES` and interpret the returned buffer according to its actual length/version.
- Comments repeatedly require length checks before reading fields added in later versions, such as `FLAGS2`, `FLAGS3`, `TEST_RESERVED`, RSS sizing fields, queue-size bitmaps, indirect map count, and `NUM_VIS_PER_PORT2`.
- Feature bits gate later command usage. Examples visible in comments include `FILTER_ACTION_MARK` gating `FILTER_ACTION_MARK_MAX`, `INIT_RXQ_WITH_BUFFER_SIZE` gating required RX buffer size selection, and `RSS_SELECTABLE_TABLE_SIZE`/RSS sizing fields gating RSS context configuration decisions.
- `MC_CMD_V2_EXTN` provides an encapsulation dispatch header: firmware or transport code will read `EXTENDED_CMD`, `ACTUAL_LEN`, and `MESSAGE_TYPE` to route and size extended MCDI commands.

## State And Data Model

The state represented here is firmware-reported NIC capability state, not host-owned mutable state. Major state groups are:

- Capability bitsets: `FLAGS1`, `FLAGS2`, and from V7 onward `FLAGS3`.
- Firmware identity: RX/TX DPCPU firmware IDs and RXPD/TXPD firmware version/type encodings.
- Hardware/license masks: `HW_CAPABILITIES` and `LICENSE_CAPABILITIES`.
- PF/VF/port topology: PF-to-port assignment array, VFs per PF, VIs per port 0-3, and V12 VIs per port 4-7.
- Queue and descriptor resources: RX/TX descriptor cache sizes, RX buffer-size guarantees, supported/guaranteed queue sizes, and RSS resources.
- PIO/CTPIO/VFIFO resources: PIO buffer count/size, VI window mode, VFIFO stuffing vFIFO and CP buffer counts.
- Filtering and stats limits: MAC stats count and maximum filter mark value.
- Test-only opaque state: V8+ `TEST_RESERVED`.
- Extended MCDI routing state: `MC_CMD_V2_EXTN_IN_MESSAGE_TYPE` and embedded command length/number.

## Dependencies

This chunk depends on protocol and driver code outside the line range for meaningful use:

- Earlier `GET_CAPABILITIES` definitions define the base command, input request, V2-V5 starts, and likely unversioned aliases consumed by driver helpers.
- Later code and command definitions consume many advertised capabilities: EVQ/RXQ/TXQ initialization, RSS context allocation, filter operations, MAE actions, NVRAM update flows, PIO buffer link/unlink, vDPA, CXL, TSA, and encapsulated MCDI.
- Macros such as `MC_CMD_FILTER_OP_V3/MATCH_MARK_VALUE`, `GET_CAPABILITIES_OUT_V2`, and `INIT_RXQ_WITH_BUFFER_SIZE` are referenced in comments but defined elsewhere.
- Constants such as `SRIOV_CTG_*` appear immediately after this chunk in later command sections, but are not needed by definitions inside this range.
- Host-side accessors must understand the generated macro convention: `_OFST` byte offsets, `_LEN` byte lengths, `_LBN` least-bit numbers, `_WIDTH` bit widths, and `_NUM` array element counts.

## Risks And Edge Cases

- Response-length handling is critical. Many fields are explicitly absent on older firmware; reading them without checking the actual response length can misparse short responses or use uninitialized memory.
- Versioned layouts are mostly repeated by copy generation. A consumer that mixes macros from different versions may read the same semantic field at a compatible offset today but still create brittle code as future versions extend the tail.
- Some semantic aliases share bit positions or enum values. Examples visible here include `INIT_EVQ_TYPE_SUPPORTED` and `INIT_EVQ_V2` at the same bit, `EQUAL_STRIDE_SUPER_BUFFER` and `EQUAL_STRIDE_PACKED_STREAM` at the same bit, `FULL_FEATURED` and deprecated `VSWITCH` firmware type aliases, and telemetry/first-packet values reusing `0x1` in development contexts.
- PF mapping fields use high-byte sentinel values. Treating them as normal port numbers or VF counts would misconfigure topology; the comment says `INCOMPATIBLE_ASSIGNMENT` should be treated like `PF_NOT_ASSIGNED` by current/old drivers.
- The RSS table-size fields require powers of two and are resource-pool constrained. A value advertised as supported does not alone guarantee all RSS contexts can be allocated concurrently.
- Queue size support differs from queue size guarantee. `SUPPORTED_QUEUE_SIZES` can still fail due to concurrent-size limitations, while `GUARANTEED_QUEUE_SIZES` is stronger.
- `TEST_RESERVED` is explicitly opaque for production drivers. Depending on individual bits would bind production behavior to test-only firmware details.
- `MC_CMD_V2_EXTN_IN_ACTUAL_LEN` is only 10 bits wide. Encapsulated-command sizing must stay within that field and should be validated against transport and buffer limits.
- The chunk ends mid-comment for the platform `MESSAGE_TYPE`; any parser/research merge should avoid concluding the platform type is absent from the protocol solely from this chunk.

## Unresolved Cross-Chunk References

- Start of `MC_CMD_GET_CAPABILITIES_V5_OUT`: the length, `FLAGS1`, firmware IDs, and earlier fields are before line 15425.
- Full `MC_CMD_GET_CAPABILITIES` command definition and input request are outside this chunk.
- Definitions for V2-V4 capability responses, mentioned by comments and likely sharing the same base layout, are outside this chunk.
- The `MC_CMD_V2_EXTN_IN_MCDI_MESSAGE_TYPE_PLATFORM` definition is introduced by a comment within this chunk but its actual macro is after line 19483.
- Commands and fields gated by the advertised bits, such as filter mark actions, MAE action-set allocation versions, RSS context operations, RXQ buffer-size initialization, NVRAM update abort/verify flows, encapsulated MCDI, TSA, and CXL configuration, are outside this chunk.
- The next command section after `MC_CMD_V2_EXTN` begins with PIO buffer linking, but it is outside the requested range and should be researched separately.


### chunk_1b98db591d89_0005 lines 19484-24509

# Chunk Research: chunk_1b98db591d89_0005

Source path: `sources/linux/drivers/net/ethernet/sfc/mcdi_pcol.h`
Line range: 19484-24509

## Scope

This chunk is a generated MCDI protocol-header slice for the Solarflare/SFC Ethernet driver. It contains C preprocessor constants only: command IDs, privilege-category bindings, request/response lengths, field offsets, field sizes, bit positions, enum values, variable-length array formulas, and shared protocol structure layouts. There are no C functions, declarations with storage, executable statements, or include-guard boundaries in this range.

The range starts just after the platform MCDI message-type enum and then defines a broad set of management-controller APIs covering PIO buffers, EVB/vswitch/vport/vadaptor management, RSS contexts, diagnostics/dumps, licensing, parser-dispatcher settings, privilege and link-state controls, tunnel UDP-port acceleration, event-queue timers, client/dynamic-client ownership, virtio queue setup, scheduler-credit checks, and the first major block of MAE (Match-Action Engine) structures and commands. The range ends mid-definition inside `MC_CMD_MAE_ACTION_SET_ALLOC_V2_IN`.

## APIs And Data Defined

PIO and EVB/resource-management commands:

- `MC_CMD_LINK_PIOBUF` and `MC_CMD_UNLINK_PIOBUF` link or unlink a push I/O buffer to a TxQ/VI instance, with `SRIOV_CTG_ONLOAD` privilege.
- `MC_CMD_VSWITCH_ALLOC`/`FREE` allocate a v-switch on an upstream port with types such as VLAN, VEB, obsolete VEPA, MUX, and TEST, plus VLAN-tag count and auto-port flag.
- `MC_CMD_VPORT_ALLOC`/`FREE`, `MC_CMD_VPORT_ADD_MAC_ADDRESS`, `MC_CMD_VPORT_DEL_MAC_ADDRESS`, `MC_CMD_VPORT_GET_MAC_ADDRESSES`, and `MC_CMD_VPORT_RECONFIGURE` manage v-port handles, VLAN tag insertion/removal, VLAN restrictions, MAC address lists, and reset-on-reconfigure reporting.
- `MC_CMD_VADAPTOR_ALLOC`/`FREE`, `MC_CMD_VADAPTOR_SET_MAC`, and `MC_CMD_VADAPTOR_QUERY` manage v-adaptors attached to upstream ports, MAC assignment, VLAN stripping/tagging, and query remaining VLAN-tag capacity.
- `MC_CMD_EVB_PORT_ASSIGN` assigns an EVB port to a PF/VF tuple.

RSS commands:

- `MC_CMD_RSS_CONTEXT_ALLOC` and `MC_CMD_RSS_CONTEXT_ALLOC_V2_IN` allocate exclusive, shared, or EF100 even-spreading RSS contexts. V2 adds requested indirection-table size.
- `MC_CMD_RSS_CONTEXT_FREE`, `SET_KEY`, `GET_KEY`, `SET_TABLE`, and `GET_TABLE` manage the opaque RSS context handle, 40-byte Toeplitz key, and 128-entry indirection table.
- `MC_CMD_RSS_CONTEXT_SET_FLAGS` and `GET_FLAGS` define legacy Toeplitz enable bits plus newer per-flow RSS mode nibbles for TCP/UDP/other over IPv4/IPv6.

Diagnostics, function state, KR tuning, and licensing:

- `MC_CMD_GET_CLOCK` returns system and DPCPU frequencies; `MC_CMD_TRIGGER_INTERRUPT` requests an interrupt level.
- `MC_CMD_DUMP_DO` and `MC_CMD_DUMP_CONFIGURE_UNSOLICITED` describe dump source/destination layouts for NVRAM, host memory, host-memory MLI, and UART. These are marked `SRIOV_CTG_INSECURE`.
- `MC_CMD_GET_FUNCTION_INFO` returns PF/VF and V2 also returns `PCIE_INTERFACE`; `MC_CMD_ENABLE_OFFLINE_BIST` enters offline BIST, tears down queues, quiesces the chip, grants exclusive MCDI ownership, and only exits by reboot.
- `MC_CMD_KR_TUNE` defines a multiplexed SerDes tuning API for RXEQ/TXEQ get/set, recalibration, eye plotting, figure of merit reads, and link-training control/commands. It includes many lane-scoped RXEQ/TXEQ parameter IDs for Huntington, Medford, Medford2, and retimer paths.
- `MC_CMD_LICENSING`, `MC_CMD_LICENSING_V3`, and `MC_CMD_GET_LICENSED_APP_STATE` cover license partition update/reporting, key validity counts, self-test result, licensed apps/features masks, and per-application licensed/not-licensed state.

Configuration, privilege, tunnel, and timer commands:

- `MC_CMD_SET_PARSER_DISP_CONFIG` sets parser-dispatcher options for TXQ multicast UDP destination lookup and v-adaptor self-transmission suppression.
- `MC_CMD_GET_WORKAROUNDS` reports implemented/enabled workaround bits corresponding to `MC_CMD_WORKAROUND`.
- `MC_CMD_PRIVILEGE_MASK` reads or conditionally sets a target PF/VF privilege mask, including admin/link/onload/PTP/filter/MAC/VLAN/insecure/TSA/MAE/client-allocation/DMA groups and the `DO_CHANGE` bit.
- `MC_CMD_LINK_STATE_MODE` reads or sets a VF link-state mode: auto, forced up, forced down, or do-not-change.
- `TUNNEL_ENCAP_UDP_PORT_ENTRY` and `MC_CMD_SET_TUNNEL_ENCAP_UDP_PORTS` configure VXLAN/Geneve UDP ports for tunnel parsing; the command can trigger resets and is described as Medford-only.
- `MC_CMD_SET_EVQ_TMR` and `MC_CMD_GET_EVQ_TMR_PROPERTIES` set/query event queue timer load/reload/mode values, with actual rounded/truncated values and register/MCDI/bug35388 timer granularity data.

Client, descriptor-address, scheduler, and VirtIO APIs:

- `CLIENT_HANDLE` defines opaque client handles, including `CLIENT_HANDLE_NULL` and `CLIENT_HANDLE_SELF`.
- `SCHED_CREDIT_CHECK_RESULT` records scheduler instance, node type/level/index, expected credits, and actual credits.
- `MC_CMD_GET_DESC_ADDR_INFO`, `GET_DESC_ADDR_REGIONS`, and `SET_DESC_ADDR_REGIONS` expose flat versus regioned descriptor-address mappings and region base target addresses. These rely on a `DESC_ADDR_REGION` structure defined outside this chunk.
- `MC_CMD_CLIENT_CMD`, `CLIENT_ALLOC`, `CLIENT_FREE`, and `SET_VI_USER` support dynamic clients, proxied commands on behalf of descendants, client tree teardown, and transferring VI user rights.
- `MC_CMD_GET_CLIENT_MAC_ADDRESSES` and `SET_CLIENT_MAC_ADDRESSES` manage permanent client MAC-address hints and describe interaction with EVB/vPort MAC lists and VirtIO vAdaptor behavior.
- `MC_CMD_CHECK_SCHEDULER_CREDITS` reports scheduler credit mismatches or all results for debugging, with request flags and an array of `SCHED_CREDIT_CHECK_RESULT`.
- `MC_CMD_VIRTIO_GET_FEATURES`, `TEST_FEATURES`, `INIT_QUEUE`, `FINI_QUEUE`, and `GET_DOORBELL_OFFSET` define net/block device feature negotiation, queue creation/destruction, migration indices, PASID/MSI-X handling, target VF selection, MAE m-port association, and BAR doorbell offsets.
- `PCIE_FUNCTION` and `MC_CMD_GET_CLIENT_HANDLE` define how callers refer to PCIe PF/VF/interface tuples and obtain a client handle for a function-type client.

MAE structures and commands:

- `MAE_FIELD_FLAGS` defines support-status and classification-affecting flags for match fields.
- `MAE_ENC_FIELD_PAIRS`, `MAE_FIELD_MASK_VALUE_PAIRS`, and `MAE_FIELD_MASK_VALUE_PAIRS_V2` define packed mask/value structures for match fields. They include ingress m-port selector, mark, EtherType, VLANs, Ethernet addresses, IPv4/IPv6 addresses, IP protocol/TOS/TTL/flags, L4 ports, TCP flags, encapsulation type, outer rule ID, encapsulated headers, VNET ID, and V2 extensions. Many payload fields are explicitly big-endian (`*_BE`).
- `MAE_MPORT_SELECTOR` defines stable selectors for assigned m-port, physical port, function, m-port ID, and multihost function forms. `MAE_LINK_ENDPOINT_SELECTOR` combines an m-port selector with a link end and includes a compatibility flat value.
- `MC_CMD_MAE_GET_CAPS`, V2, and V3 report MAE limits and capabilities: match field count, supported encapsulation types, AR and CT counters, counter lists, encap headers, action sets/lists, outer/action rules, priorities, API version, supported counter types, and supported counter counter-widths.
- `MC_CMD_MAE_GET_AR_CAPS` and `GET_OR_CAPS` return field support flags for action-rule and outer-rule match fields.
- `MC_CMD_MAE_COUNTER_ALLOC`/`FREE` allocate/free AR or CT counters and optional counter lists, including generation counts and partial-success free reporting.
- `MC_CMD_MAE_COUNTERS_STREAM_START`, `STOP`, and `GIVE_CREDITS` stream counter packets to an RxQ, with packet size, counter-type mask, V1/V2 compatibility, generation counts by counter type, and optional credit-based packetisation.
- `MC_CMD_MAE_ENCAP_HEADER_ALLOC`/`UPDATE`/`FREE` manage encapsulation metadata headers used by action rules.
- `MC_CMD_MAE_MAC_ADDR_ALLOC`/`FREE` manage MAE MAC-address IDs.
- `MC_CMD_MAE_ACTION_SET_ALLOC` starts defining action-set allocation, including VLAN push/pop, decap, mark, flag, NAT, decrement-IP-TTL, source m-port replacement, self-delivery suppression, RDP replacement flags, net-channel and LACP flags, encap header ID, delivery m-port, counter list/single counter, mark value, and source/destination MAC replacement IDs.
- The chunk ends while defining `MC_CMD_MAE_ACTION_SET_ALLOC_V2_IN` flags, after `SUPPRESS_SELF_DELIVERY_OFST`; the remainder of V2 is outside this chunk.

## Control Flow

There is no runtime control flow in this header chunk. The generated constants describe request/response wire formats and resource state transitions implemented by firmware and exercised by driver code.

The implied command flows are resource-lifecycle oriented:

1. Allocate or configure a resource using an MCDI command, receiving an opaque handle where applicable.
2. Use the returned handle in follow-up commands to set detailed state, query state, stream data, or proxy actions to another client.
3. Free or tear down the resource through the matching command.

Important visible sequences include vswitch/vport/vadaptor setup before EVB assignment, RSS context allocation before key/table/flags setup, VirtIO feature query/test before queue init, queue fini returning indices for migration into a later init, MAE capability discovery before allocating counters/encap headers/MAC IDs/action sets, and MAE counter stream start/credit/stop sequencing. `MC_CMD_KR_TUNE` is an operation-dispatch command: its first byte selects a suboperation whose typed request/response layout is also defined in this chunk.

## State And Data Effects

The macros themselves do not mutate local program state. They define protocol contracts for firmware-managed state:

- EVB/vswitch/vport/vadaptor state: upstream ports, v-switch type, VLAN tag policy, MAC lists, vAdaptor MAC/VLAN behavior, and PF/VF EVB port assignment.
- RSS state: context allocation, context type, queue span, indirection table storage, Toeplitz key, indirection table contents, and hash mode flags.
- Diagnostic state: explicit or unsolicited dumps can move data between NVRAM, host memory, host-memory MLI structures, or UART; offline BIST tears down queues and quiesces the chip.
- Function/privilege state: PF/VF identity, link-state mode, privilege masks, client handles, dynamic-client family ownership, VI user assignment, and permanent client MAC-address hints.
- Parser/tunnel/timer state: parser-dispatcher options, tunnel UDP port mappings, resets caused by tunnel configuration, EVQ timer modes and rounded actual timer durations.
- VirtIO state: device feature sets, per-queue negotiated feature bits, queue memory addresses, queue indices, PASID, MSI-X vector, target VF, m-port selection, and doorbell BAR offsets.
- MAE state: field-support capabilities, match-key structures, m-port selectors, endpoint selectors, counter IDs/lists/generation counts, streamed counter packet credits, encap header IDs, MAC address IDs, and action-set configuration.

Many identifiers are explicitly opaque or have reserved invalid values, such as RSS context `0xffffffff`, `CLIENT_HANDLE_NULL`, `MAE_MPORT_SELECTOR_NULL`, MAE counter/encap/MAC null IDs, PF/VF null values, and do-not-change sentinel values.

## Dependencies

- All command definitions depend on the broader MCDI wire-format conventions used throughout `mcdi_pcol.h`: `_IN` and `_OUT` buffers, byte offsets, field lengths, low-bit numbers, widths, `LENMIN`/`LENMAX`/`LENMAX_MCDI2`, and variable-array count macros.
- Privilege bindings depend on `SRIOV_CTG_*` categories defined elsewhere in the header or generated protocol set: `GENERAL`, `ONLOAD`, `ADMIN`, `INSECURE`, `ADMIN_TSA_UNBOUND`, `ALLOC_CLIENT`, and `MAE`.
- Several comments reference enums or structures outside this range: `PCIE_INTERFACE`, `RSS_MODE`, `DESC_ADDR_REGION`, `LICENSED_APP_ID_xxx`, `NVRAM_PARTITION_TYPE_LICENSE`, `MC_CMD_WORKAROUND`, `MAE_COUNTER_TYPE`, `MAE_COUNTER_ID`, `MAE_MPORT_END`, `MAE_FIELD_UNSUPPORTED`, `MAE_COUNTERS_PACKETISER_STREAM_START`, and capability bits from `MC_CMD_GET_CAPABILITIES`/`MC_CMD_GET_CAPABILITIES_V7`/`V9`.
- MAE action-set fields depend on resources allocated by other MAE commands: encap header IDs, counter IDs or counter-list IDs, MAC IDs, and m-port selectors.
- VirtIO queue setup depends on the VirtIO 1.1 feature-bit format, host DMA address validity, function-local VI instances, and optional PF-to-child-VF targeting.
- Descriptor-address region APIs depend on function address-space mode returned by `MC_CMD_GET_DESC_ADDR_INFO`; region operations are only valid for regioned mappings.
- Consumers must use the matching MCDI packing/unpacking helpers from the SFC driver tree. The numeric offsets and lengths are the API; macro names are also part of the compile-time contract for generated or token-pasting code.

## Risks And Invariants

- Numeric fidelity is critical. A wrong offset, length, bit position, enum value, or array-length formula silently changes the firmware wire format.
- Variable-length responses and MCDI2 maxima must be handled carefully. Several arrays have different MCDI1 and MCDI2 capacities, and count macros derive element counts from response lengths.
- Capability negotiation is required for newer fields. RSS `_MODE` flags require `ADDITIONAL_RSS_MODES`; MAE action-set V2 requires `MAE_ACTION_SET_ALLOC_V2_SUPPORTED`; MAE V2/V3 capability responses must be detected by response length; RSS allocation V2 and MAE counter-type features also depend on capabilities.
- Security boundaries are explicit but easy to misuse. Dump commands are `SRIOV_CTG_INSECURE`; offline BIST is `ADMIN_TSA_UNBOUND`; MAE commands are `SRIOV_CTG_MAE`; dynamic client allocation requires `GRP_ALLOC_CLIENT`; arbitrary DMA privileges exist in `MC_CMD_PRIVILEGE_MASK`.
- Some commands intentionally cause disruptive state changes: vPort reconfiguration can reset the v-port user function, tunnel UDP-port updates can reset all functions, offline BIST tears down queues and requires reboot, and scheduler-credit checks are meaningful only on idle NICs.
- Opaque handle semantics must be preserved. Drivers should not infer structure from RSS context IDs, client handles, MAE IDs, or m-port IDs beyond documented sentinel values.
- Endianness is part of the ABI. MAE match/action fields named `*_BE` and MAC addresses in network order must not be treated as native-endian integers.
- Free operations may return partial results. MAE counter, encap-header, and MAC free commands report IDs actually freed and include comments that invalid driver behavior can stop freeing at a failing entry.
- Some comments preserve deprecated or obsolete aliases for compatibility. Removing or renaming them can break existing consumers even if newer names exist.
- The range ends mid-structure, so local validation cannot prove `MC_CMD_MAE_ACTION_SET_ALLOC_V2_IN_LEN` coverage or all V2 fields.

## Unresolved Cross-Chunk References

- Lines before 19484 contain the start of the surrounding MCDI message-type section and the include context for this generated header.
- `MC_CMD_RSS_CONTEXT_SET_FLAGS` and `GET_FLAGS` refer to `RSS_MODE` and `ADDITIONAL_RSS_MODES`, defined outside this slice.
- `MC_CMD_GET_DESC_ADDR_REGIONS` returns `DESC_ADDR_REGION` structures, but that structure is not visible here.
- `MC_CMD_GET_WORKAROUNDS` says its enum bits must correspond with `MC_CMD_WORKAROUND`, whose command definition is outside this range.
- `PCIE_INTERFACE`, `PCIE_INTERFACE_CALLER`, `MAE_MPORT_END`, `MAE_COUNTER_TYPE`, `MAE_COUNTER_ID`, and `MAE_FIELD_UNSUPPORTED` are referenced but not fully defined in this chunk.
- The MAE field-pair structures are visible, but commands that consume them for action-rule and outer-rule insertion are not in this line range.
- `MC_CMD_MAE_ACTION_SET_ALLOC_V2_IN` begins at line 24478 and is incomplete at line 24509; later lines define the remaining V2 flags/fields and the action-set allocation response.
- The closing parts of the header, later MAE APIs, and all C call sites that pack and send these MCDI commands are outside this chunk.


### chunk_de1849bc52a9_0006 lines 24510-25920

# Chunk Research: chunk_de1849bc52a9_0006

Source path: `sources/linux/drivers/net/ethernet/sfc/mcdi_pcol.h`
Line range: 24510-25920

## Scope

This chunk is the tail of a generated MCDI protocol C header. It contains no executable functions; its API surface is a set of preprocessor constants that define firmware command IDs, privilege categories, request/response lengths, field offsets, field sizes, bit positions, enum values, and variable-array sizing helpers. Consumers use these macros to pack and unpack MCDI messages for the Solarflare/Xilinx EF100 MAE, generic table API, and X4 low-latency queue management.

The chunk starts in the middle of `MC_CMD_MAE_ACTION_SET_ALLOC_V2_IN`, defines the full `MC_CMD_MAE_ACTION_SET_ALLOC_V3_IN` variant and its shared output, then covers action set/list free/allocation, outer/action rule insertion and deletion, m-port lookup/allocation/journaling, generic table descriptors and mutations, queue handle layout, low-latency queue allocation/free, and finally closes `MCDI_PCOL_H`.

## APIs And Data Contracts

### MAE action set allocation variants

The beginning of the chunk completes `MC_CMD_MAE_ACTION_SET_ALLOC_V2_IN` by defining action flags and payload fields for VLAN push/pop, decapsulation, marking, NAT, TTL decrement, reported source m-port, RDP route replacement, LACP plugin fields, VLAN insertion fields, encapsulation header ID, delivery m-port selector, counter list or single counter ID, mark value, source/destination MAC IDs, DSCP control, and ECN control.

`MC_CMD_MAE_ACTION_SET_ALLOC_V3_IN` is advertised as conditional on `MAE_ACTION_SET_ALLOC_V3_SUPPORTED` in `MC_CMD_GET_CAPABILITIES_V10_OUT`. It mostly mirrors V2 and extends the layout to 53 bytes with:

- `RDP_OVERWRITE` at byte 51, containing `RDP_C_PL`, `RDP_D_PL`, `RDP_PL_CHAN`, and `RDP_OUT_HOST_CHAN` bits.
- `NET_CHAN` at byte 52, an outgoing `CH_VC` override for `DO_SET_NET_CHAN`, explicitly not usable with `DO_SET_SRC_MPORT`.

Both V2 and V3 depend on null/sentinel IDs from earlier chunks: `ENCAP_HEADER_ID_NULL`, `MPORT_SELECTOR_NULL`, `MAE_COUNTER_ID_NULL`, and `MAC_ID_NULL`. The single-counter fast path is valid only for counters allocated with `COUNTER_TYPE=AR`, and `COUNTER_LIST_ID` and `COUNTER_ID` are mutually exclusive.

The shared `MC_CMD_MAE_ACTION_SET_ALLOC_OUT` returns a 32-bit `AS_ID`; the high bit is guaranteed clear for real action-set IDs so clients can distinguish them from action-set-list IDs. `ACTION_SET_ID_NULL` is `0xffffffff`.

### MAE action set/list lifetime

`MC_CMD_MAE_ACTION_SET_FREE` (`0x14e`, `SRIOV_CTG_MAE`) frees one or more action-set IDs. Its request and response are variable arrays of up to 32 IDs in MCDI1/MCDI2, and comments say it has the same semantics as `MC_CMD_MAE_COUNTER_FREE`.

`MC_CMD_MAE_ACTION_SET_LIST_ALLOC` (`0x14f`, `SRIOV_CTG_MAE`) creates an action set list. The request carries a count and a variable array of action-set IDs. The final element may itself be a previously allocated ASL, creating a sublist/superlist composition to reduce resource usage. The response returns `ASL_ID`; the high bit is guaranteed set for real ASL IDs, distinguishing ASLs from action sets. `ACTION_SET_LIST_ID_NULL` is `0xffffffff`.

`MC_CMD_MAE_ACTION_SET_LIST_FREE` (`0x150`, `SRIOV_CTG_MAE`) frees one or more ASL IDs with the same variable-array/free semantics as counters.

### MAE outer rule and action rule programming

`MC_CMD_MAE_OUTER_RULE_INSERT` (`0x15a`, `SRIOV_CTG_MAE`) inserts encapsulation parsing rules and may influence lookup sequence. The request includes:

- `ENCAP_TYPE`, using `MAE_MCDI_ENCAP_TYPE`.
- `PRIO`, where lower values are higher priority and must be less than `MC_CMD_MAE_GET_CAPS_OUT.ENCAP_PRIOS`.
- `ACTION_CONTROL`/deprecated `LOOKUP_CONTROL`, with `DO_CT`, `CT_VNI_MODE`, `DO_COUNT`, `CT_TCP_FLAGS_INHIBIT`, `RECIRC_ID`, and `CT_DOMAIN` subfields.
- `COUNTER_ID`, used only with `DO_COUNT` and required to be an OR counter.
- Variable `FIELD_MATCH_CRITERIA` bytes in `MAE_ENC_FIELD_PAIRS` format.

The output returns an outer rule ID, with `OUTER_RULE_ID_NULL` as `0xffffffff`. `MC_CMD_MAE_OUTER_RULE_REMOVE` (`0x15b`) removes one or more outer rule IDs using the same batched free semantics.

`MAE_ACTION_RULE_RESPONSE` is a 16-byte structure used by action rule insert/update commands. It selects either an `ASL_ID` or an `AS_ID` (only one may be non-null), plus lookup control bits. It is an error to set both `DO_CT` and `DO_RECIRC`. If either lookup redirection flag is set, `COUNTER_ID` must name an AR counter; otherwise it must be null.

`MC_CMD_MAE_ACTION_RULE_INSERT` (`0x15c`, `SRIOV_CTG_MAE`) inserts an action rule with priority, response structure, zeroed reserved dword, and variable `MAE_FIELD_MASK_VALUE_PAIRS` match criteria. The comment ties valid masks to `MC_CMD_MAE_GET_MATCH_FIELD_CAPABILITIES`. The output returns an action rule ID, with `ACTION_RULE_ID_NULL` as `0xffffffff`.

`MC_CMD_MAE_ACTION_RULE_UPDATE` (`0x15d`) atomically changes an existing rule response. Firmware may return `ENOTSUP`; the driver fallback is delete and insert. `MC_CMD_MAE_ACTION_RULE_DELETE` (`0x155`) deletes one or more action rule IDs and returns deleted IDs.

### MAE m-port commands and descriptors

`MC_CMD_MAE_MPORT_LOOKUP` (`0x160`, `SRIOV_CTG_GENERAL`) maps a 32-bit m-port selector to a concrete m-port ID.

`MC_CMD_MAE_MPORT_ALLOC` (`0x163`, `SRIOV_CTG_MAE`) allocates m-ports for action-rule matching or delivery. The base, alias, and VNIC request variants all carry a type and a 128-bit UUID. The visible type enum values are:

- `MPORT_TYPE_ALIAS`: traffic can be sent using an override descriptor; received traffic goes to a nominated VNIC and carries alias metadata.
- `MPORT_TYPE_VNIC`: has a VNIC attached and can be used as an m-port selector during queue creation.

The alias variant also takes `DELIVER_MPORT`, which currently must be `MAE_MPORT_SELECTOR_ASSIGNED`. The alias response returns both `MPORT_ID` and a unique label used in packet metadata for traffic delivered through the alias.

`MC_CMD_MAE_MPORT_FREE` frees a previously allocated m-port ID.

`MAE_MPORT_DESC` is a 52-byte descriptor for m-port journal output. It includes:

- identity and common flags: `MPORT_ID`, `FLAGS`, and caller-visible `CAN_RECEIVE_ON`, `CAN_DELIVER_TO`, `CAN_DELETE`, `IS_ZOMBIE`.
- `MPORT_TYPE`: net port, alias, or VNIC.
- a 128-bit UUID and reserved common space.
- type-specific union-like fields at shared offsets: net port index, alias delivery m-port ID, VNIC client type, function interface, PF/VF index, and plugin reserved field.

`MC_CMD_MAE_MPORT_READ_JOURNAL` (`0x147`, `SRIOV_CTG_MAE`) drains a per-client firmware journal of m-port creations/deletions. The journal is clear-on-read and regenerated after FLR or `MC_CMD_ENTITY_RESET`. The response carries `MORE`, descriptor count, `SIZEOF_MPORT_DESC`, and a variable descriptor byte array. Drivers must stride by `SIZEOF_MPORT_DESC` because the descriptor may grow.

### Generic table API

`TABLE_FIELD_DESCR` is an 8-byte structure describing one field within a wide key/mask/response value. It names a `TABLE_FIELD_ID`, bit offset (`LBN`), bit width, mask type, and scheme version. Mask types include never selected, exact, ternary, whole-field, and longest-prefix-match.

`MC_CMD_TABLE_LIST` (`0x1c9`, `SRIOV_CTG_GENERAL`) pages through accessible `TABLE_ID` values. The request supplies the first table index; the response returns total table count and as many table IDs as fit.

`MC_CMD_TABLE_DESCRIPTOR` (`0x1ca`, `SRIOV_CTG_GENERAL`) returns table capacity, type, key/response widths, key/response field counts, priority and mask capacities, allocation flags, scheme version, and a paged array of `TABLE_FIELD_DESCR` structures. Table types are direct, BCAM, TCAM, and STCAM. If `ALLOC_MASKS` is set, STCAM entries use an allocated `MASK_ID` instead of inline mask data.

`MC_CMD_TABLE_INSERT` (`0x1cd`, `SRIOV_CTG_GENERAL`) inserts a new table entry. The request specifies table ID, key width, mask width or mask ID, response width or priority, reserved padding, and packed 32-bit words containing key, optional mask, and optional response. The packed data is little-word ordered: bits `[31:0]`, then `[63:32]`, and so on, padded at the most significant end to a 32-bit multiple. Errors include unknown table or bad parameters, existing entry, no space, or lack of permission; extended MCDI error arguments may expose raw CAM errors.

`MC_CMD_TABLE_DELETE` (`0x1cf`, `SRIOV_CTG_GENERAL`) shares the same request packing shape but deletes an existing entry. Response length is zero. The comments still mention response data generically, but for delete operations response width must be zero.

### Queue handle and low-latency queues

`MC_CMD_QUEUE_HANDLE` is a 32-bit structure used on X4 to identify both queue number and queue type in MCDI calls. Low 24 bits are the queue number; high 8 bits are queue type. Queue type enum values distinguish full-featured VI, low-latency TXQ, RXQ, and EVQ. The comments warn that the type bits must be masked off when indexing a queue in the BAR.

`MC_CMD_ALLOC_LL_QUEUES` (`0x1dd`, `SRIOV_CTG_GENERAL`) allocates low-latency X3-style queues for the current PCI function. The request supplies min/max acceptable counts for TXQs, RXQs, and EVQs. The response reports allocated counts and a variable list of `MC_CMD_QUEUE_HANDLE` values, ordered TXQs then RXQs then EVQs, not necessarily contiguous.

`MC_CMD_FREE_LL_QUEUES` (`0x1de`, `SRIOV_CTG_GENERAL`) frees a counted variable list of queue handles. Handles must previously have been allocated by `MC_CMD_ALLOC_LL_QUEUES`, and the type bits are expected to identify each queue class.

## Control Flow And Protocol Sequencing

The chunk encodes expected driver/firmware sequencing rather than C control flow:

1. Allocate prerequisite resources such as counters, MAC IDs, encap headers, and m-ports in earlier/later MAE command families.
2. Allocate one or more action sets with V2 or V3 input layouts depending on capability advertisement. Choose null sentinel IDs to disable optional actions.
3. Optionally compose action sets into ASLs. ASL IDs are deliberately high-bit distinguished from AS IDs.
4. Insert outer rules for encapsulated traffic parsing and lookup behavior.
5. Insert action rules whose response points to exactly one action set or action set list and may request CT or recirculation, but not both.
6. Update action rule responses atomically if supported; otherwise delete/insert.
7. Delete rules and free AS/ASL/m-port resources using the batched free commands.
8. Use m-port journal reads to synchronize per-client m-port state after creations, deletions, FLR, or entity reset.
9. For the generic table API, list tables, page descriptors, pack key/mask/response data according to descriptors, then insert/delete entries.
10. For low-latency queues, allocate queues by requested min/max class counts, use typed handles in MCDI calls, mask type bits for BAR indexing, and free handles explicitly.

## State And Resource Ownership

Firmware owns all stateful objects described here. Driver-visible state consists of IDs and descriptors returned by MCDI calls:

- Action set IDs, action set list IDs, outer rule IDs, action rule IDs, m-port IDs, m-port alias labels, table IDs/field descriptors, and queue handles.
- Batched free/delete commands return the subset of IDs successfully freed/deleted, mirroring `MC_CMD_MAE_COUNTER_FREE` semantics from outside this chunk.
- The m-port journal is per-client, clear-on-read state. Its `MORE` flag and descriptor count require repeated reads until drained.
- Table descriptors and `SCHEME` fields version the table programming contract; clients that do not understand a scheme are instructed to treat the table as unprogrammable.
- Low-latency queue handles encode both identity and class in a single value; the same value is passed back to firmware but only the number bits are meaningful for BAR queue indexing.

## Dependencies

Visible references to definitions outside this chunk include:

- Capability and error definitions: `MC_CMD_GET_CAPABILITIES_V10_OUT`, `MAE_ACTION_SET_ALLOC_V3_SUPPORTED`, `MC_CMD_MAE_GET_CAPS_OUT.ENCAP_PRIOS`, `MC_CMD_ERR_ENOSPC`, `ENOTSUP`, `EINVAL`, `EEXIST`, `ENOENT`, `EPERM`, and MCDI extended error argument handling.
- MAE enums and sentinels: `MAE_COUNTER_ID`, `MAE_COUNTER_TYPE=AR/OR`, `MAE_MCDI_ENCAP_TYPE`, `MAE_CT_VNI_MODE`, `MAE_MPORT_SELECTOR_ASSIGNED`, `ENCAP_HEADER_ID_NULL`, `MPORT_SELECTOR_NULL`, `MAE_COUNTER_ID_NULL`, and `MAC_ID_NULL`.
- Packed criteria structures: `MAE_ENC_FIELD_PAIRS`, `MAE_FIELD_MASK_VALUE_PAIRS`, `TABLE_ID`, and `TABLE_FIELD_ID`.
- Privilege categories: `SRIOV_CTG_MAE` and `SRIOV_CTG_GENERAL`.
- Reset and queue consumers outside the chunk: `MC_CMD_ENTITY_RESET`, queue creation commands that accept m-port selectors or `MC_CMD_QUEUE_HANDLE`, and driver code that uses BAR queue indices.

## Risks And Edge Cases

- The chunk begins mid-definition of `MC_CMD_MAE_ACTION_SET_ALLOC_V2_IN`; earlier V2 length, leading flags, and command context must be read from the previous chunk before generating a complete V2 packer.
- V3 action-set allocation is capability-gated. Sending V3 layouts without checking `MAE_ACTION_SET_ALLOC_V3_SUPPORTED` risks firmware rejection or misinterpretation.
- Several fields have explicit mutual exclusions: `COUNTER_LIST_ID` vs `COUNTER_ID`, `DO_SET_NET_CHAN` vs `DO_SET_SRC_MPORT`, `ASL_ID` vs `AS_ID`, and `DO_CT` vs `DO_RECIRC`.
- Variable array length macros must be applied carefully. Some request lengths count bytes (`1*(num)`) while others count 32-bit words (`4*(num)`) or 8-byte descriptors.
- Many free/delete commands batch IDs and return the IDs actually processed. Callers must not assume all requested IDs were freed unless response parsing confirms it.
- `MC_CMD_MAE_MPORT_READ_JOURNAL` is destructive/clear-on-read. Lost or ignored output can desynchronize the driver from firmware m-port state until a reset or explicit rebuild.
- `MAE_MPORT_DESC` overlays type-specific fields at common offsets. Consumers must branch on `MPORT_TYPE`/VNIC client type before interpreting the union-like region.
- Table insert/delete packing is descriptor-driven. Wrong widths, mask representation, word order, or padding can program different match keys than intended.
- `MC_CMD_TABLE_DESCRIPTOR_OUT_SCHEME` and `TABLE_FIELD_DESCR_SCHEME` are forward-compatibility gates. Assuming scheme 0 semantics for future schemes would be unsafe.
- Queue handles include type bits. Using the raw 32-bit handle as a BAR index without masking can access the wrong queue address.
- The final `#endif` closes the whole header, so any merge or generation error before this chunk can affect include-guard correctness for all consumers.

## Unresolved Cross-Chunk References

- The complete start of `MC_CMD_MAE_ACTION_SET_ALLOC`, including base and V2 command lengths, command ID, and any earlier flags, is in the preceding chunk.
- Definitions for `MAE_FIELD`, `MAE_MCDI_ENCAP_TYPE`, `MAE_CT_VNI_MODE`, `MAE_COUNTER_ID`, `TABLE_ID`, and `TABLE_FIELD_ID` are earlier in the file.
- The semantics of `MC_CMD_MAE_COUNTER_FREE`, repeatedly referenced by free/delete commands, are outside this chunk.
- Match-pair structure layouts (`MAE_ENC_FIELD_PAIRS`, `MAE_FIELD_MASK_VALUE_PAIRS`) are not defined here, so exact parsing of rule criteria requires earlier chunks.
- Capability discovery commands (`MC_CMD_GET_CAPABILITIES_V10_OUT`, `MC_CMD_MAE_GET_CAPS_OUT`, and `MC_CMD_MAE_GET_MATCH_FIELD_CAPABILITIES`) are referenced but not defined in this range.
- Queue creation/use commands that consume `MC_CMD_QUEUE_HANDLE` and m-port selectors are not visible in this chunk.
- The chunk ends at the file footer; there is no following source chunk for this file, but merged research must account for all prior chunks before describing whole-file coverage.


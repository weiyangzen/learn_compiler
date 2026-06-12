# Research: sources/linux/drivers/net/ethernet/sfc/siena/mcdi_pcol.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_c103fb2b5ad7_0001: lines 1-5897
- chunk_62473ec21e59_0002: lines 5898-11303
- chunk_0fd10118e0ae_0003: lines 11304-15708
- chunk_9c0b27d05c7c_0004: lines 15709-17204

## Synthesized Findings

### chunk_c103fb2b5ad7_0001 lines 1-5897

# Chunk Research: chunk_c103fb2b5ad7_0001

Source: `sources/linux/drivers/net/ethernet/sfc/siena/mcdi_pcol.h`  
Line range: 1-5897

## Scope

This chunk is the opening section of the generated MCDI protocol header for Solarflare/Xilinx Siena-family network controllers. It defines the protocol envelope, firmware boot/shared-memory constants, event formats, error code space, and command/request/response layouts from early boot/debug commands through the beginning of `MC_CMD_REBOOT_MODE`. There is no executable C control flow in this range; the exported API is a large set of preprocessor constants consumed by MCDI marshalling, event decoding, driver attach, link management, PTP, statistics, WoL, NVRAM, and reboot code elsewhere.

## APIs And Protocol Surface

- Header guard and licensing establish `MCDI_PCOL_H` as a public include contract.
- Firmware boot/shared-memory API:
  - `MC_FW_STATE_*`, `MC_FW_WARM_BOOT_OK`, `MC_FW_TEPID_BOOT_OK`, `MC_FW_RECOVERY_MODE_PCIE_INIT_OK`, and `MC_FW_BIST_INIT_OK` describe reset/boot state bits.
  - `MC_SMEM_*_DOORBELL_OFST`, `MC_SMEM_*_PDU_OFST`, `MC_SMEM_PDU_LEN`, PTP time/status offsets, and reboot/assert status dwords describe Siena MC shared-memory layout.
  - `MC_FW_VERSION_IS_BOOTLOADER()` identifies bootloader version encodings.
- MCDI framing API:
  - `MCDI_PCOL_VERSION` is `2`; comments require drivers to support v0 plus current protocol.
  - `MCDI_HEADER_*` defines the 32-bit request/response header fields: command code, resync, datalen, sequence, epoch, error, response, and extended flags.
  - `MCDI_HEADER_XFLAGS_EVREQ` requests event completion; `MCDI_HEADER_XFLAGS_DBRET` requests early doorbell return.
  - `MCDI_CTL_SDU_LEN_MAX_V1`, `_V2`, and aggregate max distinguish v1 252-byte payloads from MCDI2 1024-byte payloads.
- Error API:
  - Standard errno-like `MC_CMD_ERR_*` values are defined, plus MCDI-specific values for v-adaptors, EVB/vswitch/vport, proxy authorization, privilege, filters, clocks, queues, PCIe/datapath loss, allocated VIs/PIO buffers, and v2 argument-offset reporting.
  - `MC_CMD_ERR_PROXY_PENDING_HANDLE_OFST`, `MC_CMD_ERR_CODE_OFST`, and `MC_CMD_ERR_ARG_OFST` define error payload offsets.
- Command-number extension:
  - `MC_CMD_CMD_SPACE_ESCAPE_0` through `_7` reserve escape commands.
- Boot ROM vectors:
  - Siena/Hunt/Medford copycode, recovery/noflash, and Medford real noflash vectors are exported.
  - `MC_CMD_GET_VERSION_V0_SUPPORTED_FUNCS` declares boot ROM supported functions.
- Event APIs:
  - `MCDI_EVENT` is the primary 8-byte event layout. It defines common continuation, level, source, event-code, and data fields, then overlays command-done, link-change, sensor, firmware alert, FLR, TX/RX errors and flushes, PTP, AOE, MUM, proxy, DBRET, SUC, V2 link/module, dynamic sensor, descriptor proxy, and test events.
  - `FCDI_EVENT` and `FCDI_EXTENDED_EVENT_PPS` define FPGA-controller event formats, including reboot/assert, DDR tests, link state, timed reads, PPS, PTP, ECC, port mapping, boot result, and extended PPS timestamp arrays.
  - `MUM_EVENT` defines MUM reboot/assert/sensor/QSFP LASI events and PHY flag/technology overlays.
- Command APIs defined in this chunk:
  - Boot/debug/memory: `MC_CMD_READ32`, `WRITE32`, `COPYCODE`, `SET_FUNC`, `GET_BOOT_STATUS`, `GET_ASSERTS` including V2/V3 assertion data, `LOG_CTRL`, `GET_VERSION` including extended/V2 adapter-component version data.
  - Time/PTP: `MC_CMD_PTP` with operation-specific input/output layouts for enable/disable/transmit, NIC time read, status, adjust, synchronize, manufacturing tests, debug, FPGA read/write, clock offset/frequency adjustment, VLAN/UUID/domain filters, clock source, PPS enable, time format/attributes, timestamp corrections, time event subscription, and sync status.
  - Register and board access: `CSR_READ32`, `CSR_WRITE32`, `HP`, `STACKINFO`, `MDIO_READ`, `MDIO_WRITE`, `DBI_WRITE`, port read/write 32/128, capabilities, board config, `DBI_READX`, random seed, LTSSM history.
  - Driver/resource state: `DRV_ATTACH` with V2 driver version and extended function flags, `SHMUART`, deprecated `PORT_RESET`, replacement `ENTITY_RESET`, `PCIE_CREDITS`, `RXD_MONITOR`, `PUTS`.
  - PHY/BIST/link/MAC: `GET_PHY_CFG`, `START_BIST`, `POLL_BIST`, `FLUSH_RX_QUEUES`, `GET_LOOPBACK_MODES` plus V2, `AN_TYPE`, `FEC_TYPE`, `GET_LINK` plus V2, `SET_LINK` plus V2 module sequence, `SET_ID_LED`, `SET_MAC` plus extended controls and V2 output MTU, `PHY_STATS`, and `MAC_STATS` with V1-V4 statistic spaces.
  - Virtualization/data movement/WoL: `SRIOV`, `MEMCPY_RECORD_TYPEDEF`, `MEMCPY`, `WOL_FILTER_SET`, `WOL_FILTER_REMOVE`, `WOL_FILTER_RESET`, `SET_MCAST_HASH`.
  - NVRAM and reboot/scheduler: `NVRAM_TYPES`, `NVRAM_INFO` plus V2, `NVRAM_UPDATE_START` plus V2, `NVRAM_READ` plus V2, `NVRAM_WRITE`, `NVRAM_ERASE`, `NVRAM_UPDATE_FINISH` plus V2 verification result codes, `REBOOT`, `SCHEDINFO`, and the start of `REBOOT_MODE`.

## Control Flow

The comments describe the MCDI transaction flow:

- A client writes a request header and optional payload into MC shared memory, rings a doorbell, and must wait for exactly one response before sending the next request.
- Completion may arrive by shared-memory response for all commands or by event for commands using `MCDI_HEADER_XFLAGS_EVREQ`.
- Command-done events reuse standard MCDI header fields for sequence, datalen, and errno, so event handlers must correlate by sequence and detect reboot/error cases.
- DBRET splits command acceptance from command completion: `XFLAGS_DBRET` and `MCDI_EVENT_CODE_DBRET` allow new commands before the original background operation completes.
- Proxy authorization is asynchronous: `MC_CMD_ERR_PROXY_PENDING` returns a handle; the driver waits for `MCDI_EVENT_CODE_PROXY_RESPONSE` and resends if authorized.
- Several commands explicitly imply multi-step driver flows:
  - PTP enable/configuration, event subscription, synchronization, timestamp correction, and status queries share common `CMD` and `PERIPH_ID` fields and are selected by operation code.
  - `START_BIST` starts tests and `POLL_BIST` retrieves completion and device-specific result payloads.
  - RX queue flush requests return before flush completion; the driver must wait for flush events.
  - `DRV_ATTACH` sets or queries driver-attached/preboot/subvariant/link-change preferences; later `GET_CAPABILITIES` is referenced as the confirmation step for requested datapath firmware.
  - NVRAM update flow is lock-like: `NVRAM_UPDATE_START`, optional read/write/erase, then `NVRAM_UPDATE_FINISH`; V2 finish can run verification in the background and return/poll verification status.
  - `REBOOT` intentionally returns an error-style response with `ERR=1` and `DATALEN=0`, so normal response handling must treat that pattern specially.

## State And Data Models

- Persistent protocol state includes MCDI sequence numbers, payload lengths, response/error bits, event levels, continuation bits, source IDs, command codes, and completion mode flags.
- Shared-memory state covers per-port doorbells, PDUs, PTP time, status words, reboot/assert markers, and boot-mode/warm/tepid/recovery/BIST bits.
- Firmware identity state includes firmware versions, supported-function bitmasks, component build IDs, build timestamps, security levels, build names, board identity, SUC/CMC/FPGA/board extension flags, and assertion snapshots.
- Link/PHY state includes advertised capabilities, link partner capabilities, speeds, loopback modes, flow control, MAC faults, module/PMD readiness, FEC/AN type, media/MMD information, BIST results, and extended PMD/PCS/FEC lock flags.
- PTP state includes clock format, 32-bit or extended major/minor time fields, frequency adjustment formats, PPS/subscription state, synchronization status, timestamp corrections, manufacturing test counters, and optional 64-bit seconds capabilities.
- Statistics state includes PHY sparse counters and MAC DMA/no-DMA counter arrays. MAC stats are versioned by counter-space size: base `MC_CMD_MAC_NSTATS`, then V2 FEC counters, V3 CTPIO counters, and V4 RXDP counters.
- Virtualization/resource state includes SR-IOV enablement, VI base/scale, VF counts, driver attach flags, trusted/link-control/primary function flags, and function resource reset.
- NVRAM state includes partition type bits, partition size/erase/write size, protection/TLV/CRC/CMAC/A-B/read-only flags, physical backing identifiers, A/B target read modes, update lock semantics, and secure verification result codes.
- WoL state includes filter IDs, simple/structured filter mode, magic/Windows magic/IPv4 SYN/IPv6 SYN/bitmap/link filter payloads, and reset masks for wake filters versus lights-out offloads.

## Dependencies

- This header depends on bitfield accessor conventions used elsewhere in the driver: `_OFST`, `_LEN`, `_LBN`, `_WIDTH`, `_LO_OFST`, `_HI_OFST`, `_NUM`, `_LENMIN`, `_LENMAX`, `_LEN(num)`, and `*_NUM(len)` macros are not used directly here but are intended for generated marshalling code/macros.
- Privilege category constants such as `SRIOV_CTG_ADMIN`, `SRIOV_CTG_GENERAL`, `SRIOV_CTG_INSECURE`, and `SRIOV_CTG_LINK` are referenced but not defined in this chunk.
- Many comments reference commands and structures outside this chunk, including `MC_CMD_GET_CAPABILITIES`, `MC_CMD_GET_MAC_ADDRESSES`, `MC_CMD_NVRAM_METADATA`, `MC_CMD_SENSOR_INFO`, `MC_CMD_SET_MAC_IN/FCNTL`, `MC_CMD_DESC_PROXY_FUNC_CONFIG_SET`, `MC_CMD_DESC_PROXY_FUNC_CONFIG_COMMIT`, and later sensor/lights-out/workaround commands.
- Several constants reference platform documents or firmware behavior, for example SF-109306-TC for MAC stats generation handling, SF-116728-SW for SUC chip IDs, SF-119495-PD for l3xudp firmware, and SF-122927-TC for descriptor proxy events.
- Consumers must understand little-endian payload layout and event big-endian UART distinction noted in the comments; this header only supplies offsets and masks.

## Risks And Edge Cases

- Because this is generated protocol ABI, small offset/length/enum changes can break host-firmware compatibility; duplicated aliases must be preserved carefully.
- Some command IDs are aliases or evolved replacements:
  - `MC_CMD_PORT_RESET` and `MC_CMD_ENTITY_RESET` both use command `0x20`.
  - `MC_CMD_PTP_OP_GET_TIME_FORMAT` and `MC_CMD_PTP_OP_GET_ATTRIBUTES` both use operation `0x16`.
  - Some attach flags reuse bit positions, such as RX VI spreading inhibit and TX-only spreading at bit 5.
- Variable-length payload macros require correct bounds handling across MCDI v1 and MCDI2; many max counts differ between 252-byte and 1020-byte payloads.
- Commands marked `INSECURE` or admin-only expose memory/register/NVRAM operations; callers must enforce privilege categories and firmware-side checks.
- Event decoding has many overlays on the same 32-bit data field; handlers must branch by event code before interpreting fields.
- Link and PTP fields preserve older Siena semantics while adding Huntington/Medford/Riverhead variants; drivers must check returned length/capability bits before using extended fields.
- BIST output parsing is explicitly type- and length-dependent; callers must fall back to the generic result if they cannot parse a PHY-specific payload.
- MAC stats generation handling is subtle: legacy and extended buffers place `GENERATION_END` differently depending on DMA length.
- NVRAM update V2 verification can exceed normal MCDI timeout and hold partition locks until background processing completes; callers need polling/error handling for `PENDING` and failure result codes.
- `REBOOT` intentionally uses an unusual response pattern, so generic error paths may misreport expected reboot behavior if they ignore the command context.
- The chunk ends mid-definition of `MC_CMD_REBOOT_MODE`; its output layout and subsequent commands are outside the requested range.

## Unresolved Cross-Chunk References

- `MC_CMD_REBOOT_MODE` continues after line 5897 with remaining enum values and response layout.
- Sensor commands begin shortly after this range (`MC_CMD_SENSOR_INFO`, `MC_CMD_READ_SENSORS`) and are referenced by event/state macros here but not fully visible in this chunk.
- Later NVRAM helpers (`MC_CMD_NVRAM_TEST`, `MC_CMD_NVRAM_PARTITIONS`, `MC_CMD_NVRAM_METADATA`) are referenced or implied but not included.
- Capability commands and constants (`MC_CMD_GET_CAPABILITIES`, `SET_MAC_ENHANCED`, PM/RXDP capability flags, PTP capabilities) are referenced by comments and field semantics but defined later or elsewhere.
- Descriptor proxy command definitions are not in this chunk, while descriptor proxy events are included here.
- The driver-side marshalling macros/functions that consume these offsets are outside this header chunk, so actual call sites, locking behavior, and endian conversions require other source chunks.


### chunk_62473ec21e59_0002 lines 5898-11303

# Chunk Research: chunk_62473ec21e59_0002

Source path: `sources/linux/drivers/net/ethernet/sfc/siena/mcdi_pcol.h`
Line range: 5898-11303

## Scope

This chunk is a generated MCDI protocol-definition slice for the Solarflare/SFC Siena driver. It contains preprocessor constants for command IDs, privilege categories, request and response lengths, field offsets, bit positions, bit widths, enum values, and a set of packed structure layouts used by host driver code when constructing and decoding MCDI messages.

The range begins inside the tail of `MC_CMD_REBOOT_MODE`, exposing only the Snapper reboot-mode enum values, the `FAKE` bitfield, and `MC_CMD_REBOOT_MODE_OUT`. It then covers complete definitions for sensor, PHY, wake-on-LAN offload, NVRAM, CLP, MUM, dynamic sensor, event-control, queue, filter, VI, SR-IOV, PIO buffer, and base capability commands. The range ends inside `MC_CMD_GET_CAPABILITIES_V2_OUT`, so later V2 fields and later capability response revisions are outside this chunk.

There are no C functions, structs, or executable statements. The API surface is entirely macro data consumed by MCDI request builders, response decoders, and compile-time layout checks.

## APIs And Data Defined

- `MC_CMD_SENSOR_INFO` and `MC_CMD_READ_SENSORS` define fixed and extended sensor discovery/read protocols. Sensor info uses page-aware masks, `MC_CMD_SENSOR_INFO_ENTRY_TYPEDEF` threshold ranges, and a large sensor-type enum. Readings use DMA or an all-ones DMA address sentinel for in-response values, plus `MC_CMD_SENSOR_VALUE_ENTRY_TYPEDEF` with 16-bit value, 8-bit state, and 8-bit type.
- `MC_CMD_GET_PHY_STATE`, `MC_CMD_SETUP_8021QBB`, `MC_CMD_WOL_FILTER_GET`, `MC_CMD_ADD_LIGHTSOUT_OFFLOAD`, `MC_CMD_REMOVE_LIGHTSOUT_OFFLOAD`, and `MC_CMD_MAC_RESET_RESTORE` define link/PHY, priority-flow-control, wake filter, lights-out ARP/NS offload, and MAC reset/restore layouts.
- `MC_CMD_TESTASSERT` and `MC_CMD_WORKAROUND` expose administrative/test controls, including a V2 assert input carrying a thread index, saved program counter, and thread address, and workaround selector values such as Bug17230, Bug35388, Bug41750, Bug61265, and Bug61297 variants.
- `MC_CMD_GET_PHY_MEDIA_INFO`, `MC_CMD_NVRAM_TEST`, `MC_CMD_NVRAM_PARTITIONS`, and `MC_CMD_NVRAM_METADATA` define media EEPROM/page retrieval, NVRAM test status, partition bitmasks, and metadata fields including subtype, version words, build time, flags, description, and optional extra partition fields.
- `MC_CMD_MRSFP_TWEAK`, `MC_CMD_SENSOR_SET_LIMS`, `MC_CMD_GET_RESOURCE_LIMITS`, and `MC_CMD_GET_MAC_ADDRESSES` expose transceiver tuning, runtime sensor limit updates, EVQ/RXQ/TXQ resource limits, and base/count MAC address discovery.
- `MC_CMD_CLP` is a multiplexed command for CLP operations. Visible subcommands include default, set/get MAC, V2 set/get MAC with PCI function fields, and set/get boot flags.
- `MC_CMD_MUM` is a multiplexed MUM operation command. The chunk defines operations for null, version, raw I2C, read/write, logging, GPIO, sensor reads, clock programming, FPGA load, ATB sensor reads, QSFP operations, and DDR info, plus matching responses for variable-length reads and media data.
- `MC_CMD_DYNAMIC_SENSORS_LIST`, `MC_CMD_DYNAMIC_SENSORS_GET_DESCRIPTIONS`, and `MC_CMD_DYNAMIC_SENSORS_GET_READINGS` define the newer handle/generation based sensor API, with 64-byte sensor descriptions, 12-byte readings, generation counts, and variable arrays bounded differently for MCDI1 and MCDI2.
- `MC_CMD_EVENT_CTRL` defines a Riverhead event category subscription message for link-change, sensor, RX error, TX error, firmware alert, and MC reboot event classes.
- Shared structure layouts in this range include `EVB_PORT_ID`, `EVB_VLAN_TAG`, `BUFTBL_ENTRY`, `NVRAM_PARTITION_TYPE`, `LICENSED_APP_ID`, `LICENSED_FEATURES`, `LICENSED_V3_APPS`, `LICENSED_V3_FEATURES`, `TX_TIMESTAMP_EVENT`, `RSS_MODE`, `CTPIO_STATS_MAP`, and `QUEUE_CRC_MODE`.
- `MC_CMD_READ_REGS` exposes an insecure register read command returning a variable array of 32-bit values.
- Queue lifecycle commands define the event, RX, and TX queue protocol: `MC_CMD_INIT_EVQ`, `MC_CMD_INIT_RXQ`, `MC_CMD_INIT_TXQ`, `MC_CMD_FINI_EVQ`, `MC_CMD_FINI_RXQ`, and `MC_CMD_FINI_TXQ`. EVQ has legacy and V2 inputs, interrupt/timer/count modes, and DMA backing-page arrays. RXQ has legacy, extended, V3, V4, and V5 inputs adding packed-stream/equal-stride modes, snapshot length, buffer size, and RX prefix ID. TXQ has legacy and extended inputs with checksum, timestamp, TSOv2, CTPIO, M2M, descriptor proxy, and QBB flags.
- Buffer-table and PIO commands define Onload-facing resources: `MC_CMD_ALLOC_BUFTBL_CHUNK`, `MC_CMD_PROGRAM_BUFTBL_ENTRIES`, `MC_CMD_FREE_BUFTBL_CHUNK`, `MC_CMD_ALLOC_PIOBUF`, and `MC_CMD_FREE_PIOBUF`.
- `MC_CMD_FILTER_OP` defines base, extended, and V3 filter requests plus base and extended responses. It covers insert/remove/subscribe/unsubscribe/replace operations, match-field bitmasks, RX destinations and modes, TX destination flags, IPv4/IPv6-style address fields, VXLAN/Geneve/NVGRE VNI/VSID matching, inner-frame fields, DPDK match actions, and opaque filter handles.
- `MC_CMD_GET_PARSER_DISP_INFO` defines parser-dispatcher introspection operations for supported filter matches, insertion restrictions, security-rule information, encapsulated RX matches, and VNIC encapsulation matches.
- Port, VI, SR-IOV, and debug commands include `MC_CMD_GET_PORT_ASSIGNMENT`, `MC_CMD_SET_PORT_ASSIGNMENT`, `MC_CMD_ALLOC_VIS`, `MC_CMD_FREE_VIS`, `MC_CMD_GET_SRIOV_CFG`, `MC_CMD_SET_SRIOV_CFG`, `MC_CMD_GET_VI_ALLOC_INFO`, and `MC_CMD_DUMP_VI_STATE`.
- `MC_CMD_GET_CAPABILITIES` and the visible start of `MC_CMD_GET_CAPABILITIES_V2` define base capability flags, RX/TX datapath CPU firmware IDs, RX/TX protocol-driver firmware version fields, hardware capability bits, and licensed capability bits.

## Control Flow

This chunk has no direct runtime control flow. It influences control flow through macro-expanded message construction and validation in driver code.

Typical consuming flow:

1. Driver code allocates an MCDI input/output buffer with `MCDI_DECLARE_BUF()` using a `*_LEN`, `*_LENMIN`, or `*_LENMAX` macro from this header.
2. The caller writes fields using offsets and lengths such as `MC_CMD_READ_SENSORS_EXT_IN_DMA_ADDR_OFST` or bit definitions such as `MC_CMD_INIT_RXQ_V5_IN_DMA_MODE_LBN`.
3. The caller invokes `efx_siena_mcdi_rpc()` with a command ID such as `MC_CMD_SENSOR_INFO` or `MC_CMD_GET_PHY_STATE`.
4. Response length is checked against the visible `*_OUT_LEN` or `*_OUT_LENMIN` constants.
5. Response fields, arrays, flags, and enums are decoded using the same macro namespace.

Visible local consumers confirm this pattern for the Siena tree: `mcdi_mon.c` uses `MC_CMD_SENSOR_INFO` and `MC_CMD_READ_SENSORS` to populate monitor data, and `mcdi_port_common.c` uses `MC_CMD_GET_PHY_STATE` for link/PHY state. Many other definitions in this chunk are protocol-wide constants carried in the generated header even if not directly used by the Siena subset.

Several commands encode their own sub-dispatch flow in data fields rather than C code. `MC_CMD_CLP`, `MC_CMD_MUM`, `MC_CMD_FILTER_OP`, and `MC_CMD_GET_PARSER_DISP_INFO` all select operation-specific layouts by an `OP`, opcode, or command-header field, with the corresponding request/response variants laid out in adjacent macros.

## State And Data Effects

- The header itself has no mutable state. It defines the ABI used to exchange state with management-controller firmware.
- Sensor commands expose platform sensor tables, threshold windows, reading state, engineering sensor flags, event expectations, and the dynamic-sensor generation model.
- Queue commands affect hardware resources for event queues, RX DMA queues, TX DMA queues, interrupt vectors, timer behavior, descriptor backing memory, packet prefix formats, equal-stride super-buffer mode, checksum offload, timestamping, CTPIO, and QBB priority behavior.
- Filter commands affect parser-dispatcher state, receive delivery, RSS or dot1p contexts, multicast/unicast default handling, encapsulated traffic matching, and DPDK-specific match actions.
- NVRAM, MUM, CLP, workaround, and test commands can reach persistent configuration, board support microcontrollers, GPIOs, QSFP/media metadata, clock programming, firmware test hooks, and firmware workaround toggles.
- Capability commands provide feature-gating state used by consumers before enabling newer queue modes, filters, datapath firmware behavior, or SR-IOV/VI arrangements.

## Dependencies

- This chunk depends on the broader generated MCDI ABI conventions in `mcdi_pcol.h`: field names use `*_OFST`, `*_LEN`, `*_LBN`, `*_WIDTH`, `*_NUM`, `*_MINNUM`, and `*_MAXNUM` suffixes, and command IDs are shared across driver and firmware.
- The privilege category macros reference categories such as `SRIOV_CTG_GENERAL`, `SRIOV_CTG_LINK`, `SRIOV_CTG_ADMIN`, `SRIOV_CTG_INSECURE`, and `SRIOV_CTG_ONLOAD`, whose meanings and enforcement are outside this slice.
- Local Siena code uses these macros through MCDI helper APIs declared elsewhere, including buffer declaration/access macros and `efx_siena_mcdi_rpc()`.
- `mcdi_mon.c` depends directly on the sensor definitions in this chunk. It also relies on the page-mask and dynamic length formulas when validating `MC_CMD_SENSOR_INFO` responses.
- `mcdi_port_common.c` depends directly on `MC_CMD_GET_PHY_STATE` constants for PHY-state RPC and response decoding.
- `mcdi.h` contains capability field helper macros targeting later capability response variants; this chunk defines the base and V2 forms but not the V8 fields referenced by those helpers.
- Several documented references point to commands or events outside this chunk, such as `MC_CMD_GET_BOARD_CFG`, `MC_CMD_RSS_CONTEXT_ALLOC`, `MC_CMD_DOT1P_MAPPING_ALLOC`, `MC_CMD_VNIC_ENCAP_RULE_ADD`, `MC_CMD_GET_RX_PREFIX_ID`, `CODE_DYNAMIC_SENSORS_CHANGE`, and later `MC_CMD_GET_CAPABILITIES_V*` revisions.

## Risks And Invariants

- Numeric layout fidelity is the main invariant. Offsets, lengths, array bounds, bit positions, enum values, and command IDs are firmware ABI, so a change can compile cleanly while breaking MCDI message interpretation.
- Variable-length formulas must remain paired with their corresponding array offsets. Examples include sensor entries, MUM raw data, queue DMA address arrays, parser supported-match arrays, dynamic sensor handles/readings/descriptions, and MCDI2 maximum lengths.
- Boundary handling is important: the chunk starts mid-command and ends mid-response. Chunk-local validation must not assume a complete `MC_CMD_REBOOT_MODE` or complete `MC_CMD_GET_CAPABILITIES_V2` definition.
- Several fields intentionally alias the same byte offset or word. Examples include EVQ `TARGET_EVQ` and `IRQ_NUM`, RXQ V4/V5 `V4_DATA` and `BUFFER_SIZE_BYTES`, and VNI/VSID subfields inside the same 32-bit word. Duplicate-offset checks must account for documented unions and overlays.
- Endianness-sensitive network fields are specified as bytes in network order for filter MAC, VLAN, port, Ethernet type, and IP-address fields. Consumers must not treat all 16-bit and 32-bit fields in filter payloads as host-endian integers.
- DMA address fields are split into low/high 32-bit halves while also described as 64-bit addresses. Buffer alignment and sentinel values are part of the contract for sensors and queue setup.
- Feature gating is required. Queue modes, DPDK match actions, VXLAN/NVGRE matching, CTPIO, QBB, dynamic sensors, and capability response variants are only valid when firmware advertises support or when the appropriate firmware variant is running.
- Privilege category macros matter for SR-IOV and security. Commands marked admin, insecure, link, or Onload-facing should not be exposed as if they were general unprivileged operations.
- Generated synonym values are intentional in multiple places, such as deprecated packed-stream names and RX/TX PD firmware type aliases. Removing aliases can break older consumers even when the numeric value is unchanged.

## Unresolved Cross-Chunk References

- The complete `MC_CMD_REBOOT_MODE` input and command header are before line 5898.
- The remainder of `MC_CMD_GET_CAPABILITIES_V2_OUT` and later capability response versions are after line 11303. The visible capability data is therefore not the full capability ABI carried by this header.
- The event definitions referenced by sensor and event-control comments, especially sensor-state change and dynamic-sensor table-change events, are outside this chunk.
- MCDI helper macros and functions that actually pack/unpack these layouts are outside this chunk, so this report can identify the protocol contract but not every caller-side validation path.
- Firmware-side command implementations are not visible here; comments describe expected behavior, but response population, privilege enforcement, and hardware side effects live outside the driver source slice.
- Commands referenced by comments but not defined in this range, including RSS context allocation, dot1p mapping allocation, VNIC encapsulation rule insertion, RX prefix ID allocation, and board configuration, need other chunks for full dependency tracing.


### chunk_0fd10118e0ae_0003 lines 11304-15708

# Chunk Research: chunk_0fd10118e0ae_0003

Source: `sources/linux/drivers/net/ethernet/sfc/siena/mcdi_pcol.h`  
Line range: 11304-15708

## Scope

This chunk is part of a generated Solarflare/SFC MCDI protocol header. It defines wire-format constants for capability response variants, v2 command encapsulation, virtual switch/port/adaptor management, Onload stack IDs, 64-bit region register assignment, and RSS context management. There is no executable C control flow in this chunk; behavior is expressed through command IDs, request/response lengths, field offsets, bit positions, enum values, and comments describing firmware-side semantics.

## APIs And Message Contracts

### `MC_CMD_GET_CAPABILITIES_V2_OUT` tail fields

The chunk begins mid-definition of `MC_CMD_GET_CAPABILITIES_V2_OUT`. It covers RX/TX packet datapath firmware type enums, hardware and license capability words, and `FLAGS2` capability bits. `FLAGS2` includes TSO v2/v3, encapsulated TSO, EVQ timer control, event/RX cut-through, TX VFIFO ultra-low-latency mode, MAC stats support, EVQ init variants, timestamping, RX/TX sniffing, NVRAM verify reporting, background MCDI, MCDI DB return, CTPIO, TSA support/binding, adapter authentication, filter action flag/mark, equal-stride super-buffer/packed-stream support, L3XUDP, no-TX-checksum subvariant, VI spreading, RXDP HLB idle, RXQ creation variants, bundle update, dynamic sensors, and NVRAM polling support.

The V2 tail also defines:

- `TX_TSO_V2_N_CONTEXTS` at offset 24.
- PF-to-port assignment array at offset 26, with special values `ACCESS_NOT_PERMITTED`, `PF_NOT_PRESENT`, `PF_NOT_ASSIGNED`, and `INCOMPATIBLE_ASSIGNMENT`.
- VFs-per-PF array at offset 42.
- VIs-per-port array at offset 58.
- RX/TX descriptor cache size exponents, PIO buffer count, and PIO buffer size.

### Capability response versions V3 through V9

`MC_CMD_GET_CAPABILITIES_V3_OUT` through `MC_CMD_GET_CAPABILITIES_V9_OUT` are successive response layouts with mostly repeated baseline fields and growing tails:

- V3 length 76: preserves the main `FLAGS1`/firmware ID/PD firmware version/`FLAGS2`/resource-count layout and includes VI window mode and VFIFO stuffing counts.
- V4 length 78: adds `MAC_STATS_NUM_STATS`, used to size MAC stats DMA buffers and avoid truncation.
- V5 length 84: adds `FILTER_ACTION_MARK_MAX`, valid when filter action mark capability is set.
- V6 length 148: adds `GUARANTEED_RX_BUFFER_SIZES`, an array of 16 32-bit sizes used when RX queues must be created with explicit buffer sizes.
- V7 length 152: adds `FLAGS3`, with bits for Wake-on-LAN Etherwake, RSS even spreading, RSS selectable table size, MAE support, vDPA support, per-encap-rule RX VLAN stripping, extended-width EVQs, and unsolicited event credit.
- V8 length 160: adds an opaque 8-byte `TEST_RESERVED` field for host-side test software; production drivers are told to treat it as opaque.
- V9 length 184: adds RSS sizing/resource limits: min/max indirection table size, max exclusive-mode indirection queues, max even-spreading queues, total RSS contexts, and shared RSS table pool size.

These layouts depend heavily on response-length checking. Several comments explicitly say fields are not present on older firmware and must be gated by length.

### `MC_CMD_V2_EXTN`

`MC_CMD_V2_EXTN` (`0x7f`) is a v2 extended command encapsulation. Its 4-byte input word carries:

- 15-bit extended command number.
- 10-bit actual encapsulated command length.
- 4-bit message type.

Message type enum values distinguish normal MC-directed MCDI messages from TSA-directed messages. The comment says TSA responses of this type are not defined.

### PIO buffer link management

`MC_CMD_LINK_PIOBUF` (`0x92`, `SRIOV_CTG_ONLOAD`) links an allocated push I/O buffer handle to a TX queue/VI instance. Request length is 8 bytes, response length is 0.

`MC_CMD_UNLINK_PIOBUF` (`0x93`, `SRIOV_CTG_ONLOAD`) unlinks by TXQ/VI instance. Request length is 4 bytes, response length is 0.

### Virtual switch, v-port, and v-adaptor management

This chunk defines a stateful EVB/vswitch object model:

- `MC_CMD_VSWITCH_ALLOC` (`0x94`) creates and initializes a v-switch for an upstream port. It takes a switch type (`VLAN`, `VEB`, obsolete `VEPA`, `MUX`, test type), flags including auto-port creation, and a VLAN-tag count constraint.
- `MC_CMD_VSWITCH_FREE` (`0x95`) frees the v-switch connected to an upstream port.
- `MC_CMD_VSWITCH_QUERY` (`0x63`) is currently an empty placeholder that can check whether a v-switch is connected to a given EVB port by success or `ENOENT`.
- `MC_CMD_VPORT_ALLOC` (`0x96`) allocates a v-port under a v-switch. It takes a v-port type, auto-port and VLAN-restrict flags, VLAN tag count, and up to two packed 16-bit VLAN tags. It returns a 32-bit v-port handle.
- `MC_CMD_VPORT_FREE` (`0x97`) frees a v-port handle.
- `MC_CMD_VADAPTOR_ALLOC` (`0x98`) allocates a v-adaptor connected to a port. It takes flags for auto-vadaptor and allowing MAC changes while filters are installed, RX VLAN stripping count, transparent VLAN tag insertion/removal count and tags, and a MAC address. `AUTO_MAC` is encoded as zero.
- `MC_CMD_VADAPTOR_FREE` (`0x99`) frees by upstream port.
- `MC_CMD_VADAPTOR_SET_MAC` (`0x5d`) and `MC_CMD_VADAPTOR_GET_MAC` (`0x5e`) mutate/read the v-adaptor MAC address.
- `MC_CMD_VADAPTOR_QUERY` (`0x61`) returns port flags, v-adaptor flags, and remaining VLAN tag capacity.
- `MC_CMD_EVB_PORT_ASSIGN` (`0x9a`) assigns an EVB port to a PCI function, encoding PF and VF as two 16-bit fields in one 32-bit word.

Most of these commands use `SRIOV_CTG_GENERAL`; the PIO commands use `SRIOV_CTG_ONLOAD`.

### 64-bit region assignment

`MC_CMD_RDWR_A64_REGIONS` (`0x9b`, `SRIOV_CTG_ADMIN`) reads or writes four 32-bit region values. The request has four region fields plus a one-byte write mask; bits set in the mask write the corresponding region, clear bits read. The response always returns all four region values regardless of write mask state.

### Onload stack IDs

`MC_CMD_ONLOAD_STACK_ALLOC` (`0x9c`, `SRIOV_CTG_ONLOAD`) allocates an Onload stack ID for an upstream port and returns a 32-bit handle. `MC_CMD_ONLOAD_STACK_FREE` (`0x9d`) frees such a handle.

### RSS context management

This chunk defines RSS context lifecycle and configuration commands:

- `MC_CMD_RSS_CONTEXT_ALLOC` (`0x9e`) allocates an RSS context for an upstream port. Context types are exclusive, shared, and even spreading. It takes a queue count and returns an opaque 32-bit RSS context ID; `0xffffffff` is guaranteed invalid.
- `MC_CMD_RSS_CONTEXT_ALLOC_V2_IN` extends allocation with `INDIRECTION_TABLE_SIZE`, which must be a power of two and is bounded by V9 capability fields. It can fail with `MC_CMD_ERR_ENOSPC` if the common table pool lacks space.
- `MC_CMD_RSS_CONTEXT_FREE` (`0x9f`) releases a context.
- `MC_CMD_RSS_CONTEXT_SET_KEY`/`GET_KEY` (`0xa0`/`0xa1`) set/read a 40-byte Toeplitz key. Comments flag unresolved endianness concerns.
- `MC_CMD_RSS_CONTEXT_SET_TABLE`/`GET_TABLE` (`0xa2`/`0xa3`) set/read a fixed 128-entry, one-byte-per-entry indirection table. Comments say these are only for the default 128-entry table case.
- `MC_CMD_RSS_CONTEXT_WRITE_TABLE`/`READ_TABLE` (`0x13e`/`0x13f`) operate on portions of selectable-size indirection tables. These must be used when the `RSS_SELECTABLE_TABLE_SIZE` capability bit is set. MCDI v1 and MCDI2 maximum payload sizes differ: writes allow 62 or 254 entries, reads allow 124 or 508 requested indices and 126 or 510 returned values.
- `MC_CMD_RSS_CONTEXT_SET_FLAGS` (`0xe1`) controls RSS hashing for IPv4/TCPv4/IPv6/TCPv6 legacy enable bits plus 4-bit RSS mode fields for TCP/UDP/other IPv4/IPv6.
- `MC_CMD_RSS_CONTEXT_GET_FLAGS` (`0xe2`) begins at the end of this chunk. Its output is 8 bytes, but the detailed returned fields continue after line 15708.

## Control Flow And State

The header does not contain branches or function bodies. The implied control flow is protocol sequencing:

- Capability discovery comes first. Drivers must inspect command support, response lengths, and capability bits before using later fields or newer command variants.
- Resource allocation commands return opaque handles that must be carried into later commands and eventually freed. This applies to v-port IDs, Onload stack IDs, and RSS context IDs.
- Virtual networking setup is hierarchical: upstream port or EVB port, then v-switch, then v-port, then v-adaptor and MAC/VLAN configuration.
- RSS configuration is staged: allocate context, optionally set key, configure table or partial table depending on capability, set flags/modes, then free.
- Selectable RSS table support changes the valid command path: `WRITE_TABLE`/`READ_TABLE` replace fixed `SET_TABLE`/`GET_TABLE` when the capability bit is set.

State is firmware-owned. Host-visible state consists of handles, capability bitmaps, layout lengths, queue/table sizing limits, and externally visible configuration such as VLAN tags, MAC address, assigned PF/VF, region values, and RSS key/table/flags.

## Dependencies

Visible dependencies in this chunk include:

- Privilege category macros: `SRIOV_CTG_ONLOAD`, `SRIOV_CTG_GENERAL`, and `SRIOV_CTG_ADMIN`.
- MCDI encoding conventions: `_OFST`, `_LEN`, `_LBN`, `_WIDTH`, `_NUM`, `_LENMIN`, `_LENMAX`, and MCDI2-specific maximums.
- Earlier capability definitions and command layouts outside this range, especially the start of `MC_CMD_GET_CAPABILITIES` and `MC_CMD_GET_CAPABILITIES_V2_OUT`.
- Later definitions after line 15708 for the remainder of `MC_CMD_RSS_CONTEXT_GET_FLAGS_OUT`.
- External command references: `MC_CMD_FILTER_OP_V3/MATCH_MARK_VALUE`, `MC_CMD_GET_CAPABILITIES_V9`, `MC_CMD_ERR_ENOSPC`, `INIT_RXQ_WITH_BUFFER_SIZE`, `ADDITIONAL_RSS_MODES`, `RSS_MODE`, `RSS_SELECTABLE_TABLE_SIZE`, and default RSS limits when V9 is unavailable.
- Firmware/platform semantics for Huntington, Medford, Medford2, EF100 and later, MAE, vDPA, TSA, CTPIO, EVB, Onload, and Snapper test behavior.

## Risks And Edge Cases

- Versioned capability responses are append-only but not interchangeable. Consumers must check actual response length before reading V2/V3/V7/V8/V9 tail fields.
- Several enum values are aliases or reused across firmware variants, for example `FULL_FEATURED` and deprecated `VSWITCH`, and telemetry/test variants sharing value `0x1`. Code must interpret values in the correct field context.
- PF-to-port and VFs-per-PF arrays use sentinel values in byte-sized fields. Treating them as ordinary port/count values would misconfigure PF/VF topology.
- `INCOMPATIBLE_ASSIGNMENT` is explicitly a forward-compatibility sentinel. Current drivers are instructed to treat it like not assigned, while future drivers may need a new mapping field.
- `MAC_STATS_NUM_STATS` is used to size DMA buffers; undersized buffers cause truncated stats.
- `FILTER_ACTION_MARK_MAX` is only meaningful if the filter mark capability is present.
- RX buffer-size constraints are only relevant when `INIT_RXQ_WITH_BUFFER_SIZE` is set; an empty guaranteed-size list means no concurrent-size limitation.
- VI window mode changes address mapping and CTPIO availability. In 8K mode, CTPIO is not mapped.
- `TEST_RESERVED` is opaque for production drivers; relying on its bits outside test software is fragile.
- RSS V2 allocation requires power-of-two table sizes and shared pool capacity. Allocation can fail due to table-pool pressure, not only context-count exhaustion.
- Fixed 128-byte RSS table commands are invalid for selectable-size table mode. Mixing command families risks truncation or firmware rejection.
- `ADDITIONAL_RSS_MODES` gates use of RSS mode fields. Older firmware may reject `FLAGS > 0xff` with `EINVAL`.
- Toeplitz key comments explicitly note unresolved endianness issues.
- The chunk ends inside the `MC_CMD_RSS_CONTEXT_GET_FLAGS_OUT` explanatory comment, so the complete output field breakdown is unresolved here.

## Unresolved Cross-Chunk References

- The beginning of `MC_CMD_GET_CAPABILITIES_V2_OUT` and earlier capability versions are outside this chunk.
- The remainder of `MC_CMD_RSS_CONTEXT_GET_FLAGS_OUT` appears after line 15708.
- Definitions for `RSS_MODE`, MCDI error values, command dispatch helpers, and field extraction macros are not visible in this chunk.
- Actual Linux driver call sites that consume these constants are outside this header chunk and are needed to confirm runtime sequencing and compatibility checks.
- Firmware behavior for obsolete/test-only v-switch/v-port types, TSA message handling, Snapper test semantics, and platform-specific firmware IDs is only hinted by comments here.


### chunk_9c0b27d05c7c_0004 lines 15709-17204

# Chunk Research: chunk_9c0b27d05c7c_0004

Source path: `sources/linux/drivers/net/ethernet/sfc/siena/mcdi_pcol.h`
Line range: 15709-17204

## Scope

This chunk is the final slice of the generated Solarflare/Xilinx MCDI protocol header. It starts in the tail of the `MC_CMD_RSS_CONTEXT_GET_FLAGS` response field layout and runs through the end of the include guard at `#endif /* MCDI_PCOL_H */`.

The range is preprocessor-only protocol data. It defines command IDs, privilege categories, request and response lengths, byte offsets, bit positions, field widths, array sizing macros, enum constants, and a few shared wire-structure layouts. There are no C functions, inline helpers, declarations with storage, or executable statements in this chunk.

## APIs And Data Defined

- RSS context flag output continuation:
  - Defines the `MC_CMD_RSS_CONTEXT_GET_FLAGS_OUT_FLAGS` field at offset 4 with legacy Toeplitz enable bits for IPv4/TCPv4/IPv6/TCPv6 and newer 4-bit RSS mode fields for TCP/UDP/other IPv4 and IPv6 traffic.
  - The leading comment explains a cross-version compatibility invariant: old enable bits and new mode bits must allow GET results to be reused for SET across old/new driver and firmware combinations.
- V-port and EVB operations:
  - `MC_CMD_VPORT_ADD_MAC_ADDRESS`, `MC_CMD_VPORT_DEL_MAC_ADDRESS`, and `MC_CMD_VPORT_GET_MAC_ADDRESSES` operate on a v-port ID plus 6-byte MAC addresses; GET returns a variable-length MAC array with larger MCDI2 maxima.
  - `MC_CMD_VPORT_RECONFIGURE` replaces VLAN tags and/or MAC addresses using flags, up to two 16-bit VLAN tags packed into one word, four MAC address slots, and an output `RESET_DONE` flag.
  - `MC_CMD_EVB_PORT_QUERY` returns v-port flags and the count of VLAN tags available to a connected v-adaptor.
- Diagnostic, clock, interrupt, boot, fuse, and PSU commands:
  - `MC_CMD_GET_CLOCK` returns system and DPCPU frequencies.
  - `MC_CMD_TRIGGER_INTERRUPT` triggers a function-relative interrupt level.
  - `MC_CMD_SHMBOOT_OP` has an admin-only `PUSH_SLAVE_DATA` operation.
  - `MC_CMD_SET_PSU` is insecure and adjusts PSU voltage rail parameters.
  - `MC_CMD_GET_FUNCTION_INFO` reports PF and VF numbers.
  - `MC_CMD_ENABLE_OFFLINE_BIST` is admin-only and puts the chip into offline BIST until reboot.
  - `MC_CMD_READ_FUSES` reads variable-length OTP fuse data.
  - `MC_CMD_FUSE_DIAGS` returns mismatch, bad-bit, and checksum diagnostics for three fuse areas.
- Licensing APIs:
  - Legacy `MC_CMD_LICENSING`, `MC_CMD_GET_LICENSED_APP_STATE`, and `MC_CMD_LICENSED_APP_OP` support non-V3 licensing state, validation, masking, and key statistics.
  - V3/Medford commands include `MC_CMD_LICENSING_V3`, `MC_CMD_LICENSING_GET_ID_V3`, `MC_CMD_GET_LICENSED_V3_APP_STATE`, `MC_CMD_GET_LICENSED_V3_FEATURE_STATES`, `MC_CMD_LICENSED_V3_VALIDATE_APP`, `MC_CMD_LICENSED_V3_MASK_FEATURES`, and `MC_CMD_LICENSING_V3_TEMPORARY`.
  - V3 data uses 64-bit application/feature masks split into low/high 32-bit offsets, ECDSA validation material, expiration metadata, base/v-adaptor MAC addresses, temporary-license async status, and reserved output regions.
- Parser, port mode, workaround, privilege, and link-state commands:
  - `MC_CMD_SET_PARSER_DISP_CONFIG` and `MC_CMD_GET_PARSER_DISP_CONFIG` set/read parser-dispatcher settings keyed by type and entity.
  - `MC_CMD_GET_PORT_MODES` has base and V2 responses; V2 adds engineering-only port modes distinct from production modes.
  - `MC_CMD_OVERRIDE_PORT_MODE` stores an admin-only warm-reboot port-mode override in MC persistent data until cold reboot.
  - `MC_CMD_GET_WORKAROUNDS` returns implemented and enabled workaround bitmasks for named firmware/hardware bugs.
  - `MC_CMD_PRIVILEGE_MASK` reads or conditionally sets a function privilege mask, using `DO_CHANGE` in the high bit to distinguish read-only from write.
  - `MC_CMD_LINK_STATE_MODE` reads or sets VF link state mode, with `DO_NOT_CHANGE` for read-only queries.
  - `MC_CMD_PRIVILEGE_MODIFY` modifies privilege masks for groups of PCIe functions.
- Tunnel and VNIC encapsulation APIs:
  - `TUNNEL_ENCAP_UDP_PORT_ENTRY` maps a 16-bit UDP port to a 16-bit tunnel protocol, with named VXLAN and Geneve ports/protocols.
  - `MC_CMD_SET_TUNNEL_ENCAP_UDP_PORTS` configures tunnel encapsulation UDP ports and may report that a reset is happening.
  - `MC_CMD_VNIC_ENCAP_RULE_ADD` adds per-VNIC encapsulation detection rules with match flags for ethertype, outer VLAN, destination IP, IP protocol, and destination port; it returns a handle.
  - `MC_CMD_VNIC_ENCAP_RULE_REMOVE` removes a rule by the handle returned by ADD.
- Shared structure definitions:
  - `FUNCTION_PERSONALITY` defines personality IDs including null, EF100, virtio-net, virtio-blk, acceleration management, and acceleration user functions.
  - `PCIE_FUNCTION` defines an 8-byte interface/PF/VF tuple with wildcard and null values for PF and VF fields and host/AP interface IDs.

## Control Flow

There is no runtime control flow in this chunk. The visible control-flow model is the MCDI request/response protocol encoded by macros:

1. Driver code includes this header and allocates an MCDI request buffer sized with an `*_IN_LEN`, `*_IN_LENMIN`, or `*_IN_LEN(num)` macro.
2. The driver writes fields at the specified byte offsets and bit locations, usually through MCDI packing helpers defined outside this chunk.
3. Firmware dispatches by the `MC_CMD_*` command ID and enforces the `MC_CMD_0x*_PRIVILEGE_CTG` category.
4. Driver code interprets the response buffer using `*_OUT_LEN`, `*_OUT_LENMIN`, `*_OUT_LENMAX`, `*_OUT_*_OFST`, and array-count macros.

Several command families imply firmware state transitions or asynchronous control flow even though this header only defines their wire layout:

- `MC_CMD_VPORT_RECONFIGURE` may reset the v-port user before applying VLAN/MAC changes and reports `RESET_DONE`.
- `MC_CMD_ENABLE_OFFLINE_BIST` tears down queues, quiesces the chip, and requires reboot to exit.
- `MC_CMD_LICENSING_V3` report operations can return `EAGAIN` while license processing is in progress.
- `MC_CMD_LICENSING_V3_TEMPORARY_SET` is asynchronous; clients poll `MC_CMD_LICENSING_V3_TEMPORARY_STATUS`.
- `MC_CMD_SET_TUNNEL_ENCAP_UDP_PORTS` can cause all functions to see a reset and reports this via `RESETTING`.
- `MC_CMD_VNIC_ENCAP_RULE_ADD` rejects duplicate, unsupported, overlapping, or table-full rules via documented firmware errors and returns a handle for later removal.

## State And Data Effects

- The header itself has no mutable state.
- Consumers use these macros to read and mutate firmware-managed NIC state: v-port MAC/VLAN configuration, EVB port limits, interrupt generation, boot support state, PSU voltage settings, function identity, offline BIST mode, OTP/fuse diagnostic data, licensing state, parser-dispatcher settings, board port mode overrides, workaround masks, PCIe function privileges, VF link-state mode, tunnel parser UDP ports, and VNIC encapsulation rule tables.
- Privilege category macros classify command access as `SRIOV_CTG_GENERAL`, `SRIOV_CTG_ADMIN`, or `SRIOV_CTG_INSECURE`; this is part of the authorization contract used by command dispatch and SR-IOV policy.
- Variable-length response/input macros encode protocol bounds, including distinct MCDI1 and MCDI2 maxima. Drivers must size buffers using the negotiated transport capacity, not only the fixed field offsets.
- The licensing and VNIC rule commands expose durable or semi-durable state:
  - V3 temporary licenses survive MC reboot but are erased on adapter power cycle.
  - VNIC encapsulation add returns a rule handle that must be retained by the caller for removal.
  - Port mode override survives warm MC reboot but is reset by cold reboot.

## Dependencies

- This chunk depends on earlier definitions in the same header for common privilege category names, MCDI packing conventions, related command families, and enum namespaces referenced in comments.
- Several field comments reference constants defined outside this chunk:
  - `MC_CMD_VPORT_ALLOC` and v-port flags such as `FLAG_VLAN_RESTRICT`.
  - `LICENSED_APP_ID_xxx`, `LICENSED_V3_APPS_xxx`, and `LICENSED_V3_FEATURES_xxx`.
  - `TLV_PORT_MODE_*`.
  - `MC_CMD_WORKAROUND`.
  - `MAE_MPORT_SELECTOR_ASSIGNED` and `MAE_MCDI_ENCAP_TYPE`.
  - `MC_CMD_GET_PARSER_DISP_INFO` with `OP_GET_SUPPORTED_VNIC_ENCAP_RULE_MATCHES`.
- Driver call sites outside this chunk are expected to use MCDI helper APIs to pack/unpack little-endian fields, set bitfields by LBN/WIDTH macros, submit commands, and interpret firmware error codes such as `ENOENT`, `EINVAL`, `EAGAIN`, `EALREADY`, `EOPNOTSUPP`, and `ENOSPC`.
- Some comments reference external design documents or firmware internals, including V3 licensing material, ServerLock/TSA behavior, and function-personality specifications.

## Risks And Invariants

- Wire-layout exactness is the main invariant. Changing any command ID, field offset, length, bit number, width, array count formula, or max length can break ABI compatibility between driver and firmware.
- This chunk starts mid-command, so `MC_CMD_RSS_CONTEXT_GET_FLAGS` cannot be fully understood from this range alone. In particular, response length and context fields are defined before line 15709.
- The header is generated-style protocol data. Manual edits risk desynchronizing the Linux driver from firmware definitions.
- Commands with `SRIOV_CTG_INSECURE` or admin privileges are security-sensitive. Misclassifying `SET_PSU`, fuse reads/diagnostics, offline BIST, privilege modification, tunnel-port programming, or port-mode override could expose unsafe operations to the wrong function.
- `MC_CMD_PRIVILEGE_MASK_IN_DO_CHANGE` uses the high bit of `NEW_MASK` as a write-enable flag. Callers that omit it perform only a read; callers that set it unintentionally may change privileges.
- Several fields are network-order byte arrays rather than host-order integers, notably MAC addresses, ethertype, VLAN VID wrapper data, destination IP, and destination port in encapsulation rules. Packing them as native-endian integers would produce wrong firmware matches.
- Variable-length arrays must respect both count fields and transport maxima. The `*_NUM(len)` formulas assume a valid response length at or above the fixed prefix; callers must avoid underflowing length arithmetic.
- The VNIC encapsulation rule API documents nondeterministic behavior for overlapping rules. Driver-side validation is required because firmware may choose a random matching rule.
- Some command comments document reset side effects. Callers must be prepared for queue/function resets after v-port reconfiguration and tunnel UDP port changes.
- The final `#endif` closes the whole `MCDI_PCOL_H` include guard; any chunk merge or regeneration must preserve the single header guard boundary.

## Unresolved Cross-Chunk References

- The beginning of `MC_CMD_RSS_CONTEXT_GET_FLAGS` and related RSS context SET definitions are before this chunk.
- Definitions for v-switch/v-port allocation, v-adaptor creation, EVB port flags, parser-dispatcher info queries, MAE encapsulation enum values, workaround command enums, and licensed application/feature IDs are outside this range.
- The actual MCDI helper functions and command call sites in the sfc/siena driver are outside this header chunk, so buffer packing, locking, retry behavior, and firmware error handling cannot be verified here.
- Firmware-side implementations of these commands are not present in the Linux source tree chunk; documented reset behavior, privilege enforcement, async license processing, and rule-table limits are protocol contracts visible only through comments and macros here.
- The report covers the terminal chunk only and does not synthesize the final per-file research for `mcdi_pcol.h`.


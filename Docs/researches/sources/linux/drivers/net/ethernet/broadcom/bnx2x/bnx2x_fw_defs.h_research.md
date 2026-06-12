# Research: sources/linux/drivers/net/ethernet/broadcom/bnx2x/bnx2x_fw_defs.h

## Purpose

`bnx2x_fw_defs.h` is the firmware-definition companion for the Broadcom/QLogic bnx2x driver. It provides generated firmware RAM offset macros, Ethernet fast-path sizing constants, status-block limits, protocol state encodings, timing constants, and feature limits used by the driver when programming on-chip Storm memories and host rings.

The file does not implement runtime logic. Its primary role is to bind C driver code to firmware layout contracts through macros that evaluate offsets from the firmware `IRO` table and constants that size rings, queues, filters, RSS state, and protocol resources.

## Important APIs/Data Structures

- `CSTORM_*_OFFSET`, `TSTORM_*_OFFSET`, `USTORM_*_OFFSET`, and `XSTORM_*_OFFSET` macros compute internal RAM addresses from `IRO[index].base`, `IRO[index].m1`, `IRO[index].m2`, `IRO[index].m3`, and `IRO[index].size`.
- Size macros such as `CSTORM_STATUS_BLOCK_SIZE`, `CSTORM_SYNC_BLOCK_SIZE`, `XSTORM_SPQ_DATA_SIZE`, `USTORM_AGG_DATA_SIZE`, and `USTORM_TPA_BTR_SIZE` expose firmware object sizes.
- Ethernet ring constants include `X_ETH_LOCAL_RING_SIZE`, `U_ETH_LOCAL_BD_RING_SIZE`, `U_ETH_LOCAL_SGE_RING_SIZE`, `U_ETH_SGL_SIZE`, `U_ETH_NUM_OF_SGES_TO_FETCH`, `U_ETH_MAX_SGES_FOR_PACKET`, and page-derived counts such as `U_ETH_BDS_PER_PAGE`, `U_ETH_SGES_PER_PAGE`, and `TU_ETH_CQES_PER_PAGE`.
- RSS and filtering limits include `T_ETH_INDIRECTION_TABLE_SIZE`, `T_ETH_RSS_KEY`, `ETH_NUM_OF_RSS_ENGINES_E2`, `FILTER_RULES_COUNT`, `MULTICAST_RULES_COUNT`, and `CLASSIFY_RULES_COUNT`.
- Resource-capability constants describe chip-generation limits: `ETH_MAX_RX_CLIENTS_E1`, `ETH_MAX_RX_CLIENTS_E1H`, `ETH_MAX_RX_CLIENTS_E2`, `MAX_STAT_COUNTER_ID_*`, `MAX_MAC_CREDIT_*`, `MAX_VLAN_CREDIT_*`, and `ETH_MAX_AGGREGATION_QUEUES_*`.
- Common firmware constants include `MC_PAGE_SIZE`, `HC_SP_SB_MAX_INDICES`, `HC_SB_MAX_INDICES_E1X`, `HC_SB_MAX_INDICES_E2`, `HC_SB_MAX_SB_E1X`, `HC_SB_MAX_SB_E2`, `MAX_RAMRODS_PER_PORT`, `FW_LOG_LIST_SIZE`, `MAX_COS_NUMBER`, `MAX_TRAFFIC_TYPES`, and `MAX_PFC_PRIORITIES`.

## Control Flow

There is no direct control flow in this header. The effective flow is macro expansion in caller code:

1. Caller selects a firmware object by Storm, protocol, PF/function/status-block id, or queue id.
2. The macro indexes the global `IRO` layout table and applies multipliers for the selected dimensions.
3. Caller passes the resulting byte offset or size to register/internal-memory access helpers.

The `*_PER_PAGE`, mask, and minimum-CQE constants also shape allocation and producer/consumer wrap logic elsewhere by deriving ring geometry from `PAGE_SIZE` and `STRUCT_SIZE(...)`.

## Dependencies

- Assumes a visible `IRO` array with entries containing at least `base`, `m1`, `m2`, `m3`, and `size`.
- Uses type/size macros and structures defined elsewhere, including `PAGE_SIZE`, `STRUCT_SIZE`, `BITS_TO_BYTES`, `eth_tx_bd`, `eth_rx_bd`, `eth_rx_sge`, `eth_rx_cqe`, and `event_ring_elem`.
- References protocol constants such as `ETH_CONNECTION_TYPE`, `TOE_CONNECTION_TYPE`, and `RDMA_CONNECTION_TYPE`.
- Shares constants with `bnx2x_hsi.h`, which includes this file and uses values such as `HC_SB_MAX_INDICES_*`, `FILTER_RULES_COUNT`, `MULTICAST_RULES_COUNT`, `CLASSIFY_RULES_COUNT`, `T_ETH_INDIRECTION_TABLE_SIZE`, and `T_ETH_RSS_KEY`.

## Integration Points

- Firmware initialization and runtime paths use the Storm offset macros to write status blocks, sync blocks, slow-path queues, event rings, iSCSI/FCoE state, pause flags, and VF/PF channel state.
- Ethernet fast-path code depends on the ring geometry constants to allocate BD/CQE/SGE rings and calculate next-page behavior.
- Classification, multicast, filtering, and RSS ramrod structures in `bnx2x_hsi.h` use the rule-count and table-size constants from this header.
- Congestion, DCB, and function initialization paths use `MAX_COS_NUMBER`, traffic-type limits, and protocol state encodings to coordinate with firmware.

## Risks

- The `IRO` indices are generated layout contracts; an index mismatch between this header and the loaded firmware image would send driver writes to incorrect firmware memory.
- Several macros combine `PAGE_SIZE` with firmware structure sizes. Any ABI drift in the referenced HSI structures changes ring page counts and masks.
- Offset macros do not bounds-check PF, VF, SB, queue, or index arguments. Callers must supply values valid for the active chip mode and firmware.
- Constants distinguish E1, E1H, E2, and E3-style limits. Using the wrong generation-specific limit can overrun firmware resources or underutilize hardware.

## Test/Build Signals

- This header should compile only in contexts where the firmware IRO table, HSI structures, and size macros are already available.
- Build failures around undefined `IRO`, `STRUCT_SIZE`, or HSI structure names indicate include-order or firmware-header integration problems.
- Runtime smoke signals include successful firmware load, status-block setup, RSS/filter ramrod completion, and absence of firmware asserts from the `*_ASSERT_LIST_*` areas.
- Ring tests should exercise page wrapping for BD, CQE, and SGE rings because this file defines the per-page masks used by those paths.

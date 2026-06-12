# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb4/t4_tcb.h

## Purpose

`t4_tcb.h` defines word numbers, shifts, masks, and value encoders for selected fields in the Chelsio TCP Control Block. These definitions let driver code build `CPL_SET_TCB_FIELD` masks/values and interpret `CPL_GET_TCB` data for TCP offload state, routing indexes, RSS steering, timestamps, sequence numbers, receive windows, receive queue state, and TCB flags.

## Important APIs/Data Structures

- Each TCB field group names the 64-bit TCB word with `_W`, bit shift with `_S`, mask with `_M`, and encoder with `_V(x)`.
- Routing and source-MAC fields include `TCB_L2T_IX_*` and `TCB_SMAC_SEL_*`.
- `TCB_T_FLAGS_*` describes the full TCB flags word; `TCB_FIELD_COOKIE_TFLAG` provides the cookie used for TCB flag-field operations.
- Individual flag shifts include `TF_DROP_S`, `TF_DIRECT_STEER_S`, `TF_LPBK_S`, `TF_CCTRL_ECE_S`, `TF_CCTRL_CWR_S`, `TF_CCTRL_RFR_S`, `TF_RX_PDU_OUT_S`, `TF_CORE_BYPASS_*`, and `TF_NON_OFFLOAD_*`.
- State and steering fields include `TCB_RSS_INFO_*` and `TCB_T_STATE_*`.
- Timestamp and sequence/window fields include `TCB_TIMESTAMP_*`, `TCB_RTT_TS_RECENT_AGE_*`, `TCB_T_RTSEQ_RECENT_*`, `TCB_TX_MAX_*`, `TCB_SND_UNA_RAW_*`, `TCB_SND_NXT_RAW_*`, `TCB_SND_MAX_RAW_*`, `TCB_RCV_NXT_*`, and `TCB_RCV_WND_*`.
- Receive/offload buffer state is represented by word selectors such as `TCB_RX_FRAG2_PTR_RAW_W`, `TCB_RX_FRAG3_LEN_RAW_W`, `TCB_RX_FRAG3_START_IDX_OFFSET_RAW_W`, `TCB_PDU_HDR_LEN_W`, and `TCB_RQ_START_*`.

## Control Flow

There is no executable control flow. Typical caller flow is:

1. Choose the TCB word number for the target field.
2. Build a bit mask from `_M` and `_S`, or use a predefined full-field mask.
3. Encode the new value with `_V(x)`.
4. Send a `CPL_SET_TCB_FIELD` request from `t4_msg.h` using the word, mask, value, and optional cookie.
5. For reads, request a TCB word and decode selected fields with the same word/shift/mask contract.

## Dependencies

This header has no includes but uses `__u64` in some encoders. It therefore depends on being included after Linux type definitions or in a context where `__u64` is already available. It is designed to be used with CPL TCB structures from `t4_msg.h`.

## Integration Points

The direct integration point is TCB access via `cpl_get_tcb`, `cpl_set_tcb_field`, and related reply structures. Higher-level cxgb4 offload code uses these macros to change per-connection flags such as drop, direct steering, loopback, non-offload, and core bypass, or to inspect TCP state, sequence numbers, timestamps, and receive-window state.

## Risks

- TCB layout is a hardware/firmware ABI. Wrong word numbers, shifts, or masks can update unrelated connection state.
- `TCB_T_FLAGS_*` is defined twice with equivalent values, which is harmless but can hide future divergence during edits.
- `_V(x)` macros do not mask input values, so callers must constrain values before encoding.
- Several macros only provide word numbers without shifts or masks. Callers need companion layout knowledge before interpreting those raw words.
- Missing `__u64` type definitions cause compile errors if included outside the expected Linux driver context.

## Test/Build Signals

Build coverage catches missing type definitions and macro references. Runtime signals are tied to offload behavior: successful TCB set/get replies, expected connection state transitions, correct RSS steering, no unexpected drops, and stable sequence/window handling. Bad definitions may surface as `CPL_SET_TCB_RPL` errors, offloaded connection stalls, incorrect receive placement, or malformed TCP behavior.

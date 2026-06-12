# Research: sources/linux/include/net/llc_s_ac.h

## Purpose
This header declares SAP component state-machine actions for LLC Type 1 service handling. The actions deliver unitdata, send UI/XID/TEST frames, report status, and surface XID/TEST indications to upper layers.

## Important APIs/data structures
- SAP action IDs include `SAP_ACT_UNITDATA_IND`, `SAP_ACT_SEND_UI`, `SAP_ACT_SEND_XID_C`, `SAP_ACT_SEND_XID_R`, `SAP_ACT_SEND_TEST_C`, `SAP_ACT_SEND_TEST_R`, `SAP_ACT_REPORT_STATUS`, `SAP_ACT_XID_IND`, and `SAP_ACT_TEST_IND`.
- `llc_sap_action_t` is the common callback type: `int (*)(struct llc_sap *sap, struct sk_buff *skb)`.
- Declared callbacks implement unitdata indication, UI send, XID command/response send, TEST command/response send, status reporting, XID indication, and TEST indication.

## Control flow
The SAP state machine selects transitions based on events from `llc_s_ev.h` and runs arrays of `llc_sap_action_t` callbacks. Actions either deliver data/status to SAP users or construct and return Type 1 management/data PDUs.

## Dependencies
The header forward-declares `struct llc_sap` and `struct sk_buff`. Implementations depend on PDU builders from `llc_pdu.h`, frame allocation and send helpers from `llc_sap.h`, and SAP state from `llc.h`.

## Integration points
`llc_s_st.h` embeds `llc_sap_action_t` in SAP transition records. `llc_sap_handler` from `llc.h` is the packet-dispatch entry point that eventually drives these actions. Type 1 packet construction integrates with `llc_build_and_send_ui_pkt`, `llc_build_and_send_test_pkt`, and `llc_build_and_send_xid_pkt`.

## Risks
Action IDs must match the arrays used by the SAP state table. UI/XID/TEST responses must preserve the correct SAP/MAC direction and command/response bits or upper-layer protocol exchanges fail silently. Since SAP actions operate on skbs, ownership and return-path handling must be clear to avoid leaks or double frees.

## Test/build signals
Build signals include the SAP state table resolving all action prototypes. Runtime signals should cover unitdata indication, UI send, XID request/response, TEST request/response including payload echo, status reporting, and SAP activation/deactivation transitions that execute these actions.

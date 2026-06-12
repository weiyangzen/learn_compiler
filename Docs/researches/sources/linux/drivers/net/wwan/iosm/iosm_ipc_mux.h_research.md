# Research: sources/linux/drivers/net/wwan/iosm/iosm_ipc_mux.h

## Purpose
This header defines IOSM IP MUX protocol constants, commands, state, session data, aggregation metadata, and public MUX lifecycle APIs.

## Important APIs/Data Structures
Important types include `enum mux_event`, `enum mux_state`, `enum ipc_mux_protocol`, `enum ipc_mux_ul_flow`, `struct mux_session`, `struct mux_adb`, `struct mux_acb`, `struct iosm_mux`, and `struct ipc_mux_config`. It declares MUX init/deinit, session open/close, active protocol query, max-session query, and TX restart checks.

## Control Flow
The structures model an inactive/active/error MUX state machine. Sessions are opened with command blocks, data is accumulated into Lite datagrams or Aggregation ADBs, and flow-control metadata tracks whether netdev TX should stop or restart.

## Dependencies
It includes `iosm_ipc_protocol.h`, which provides IMEM/protocol types and shared constants. Several fields reference PCIe, WWAN, protocol, and SKB queue types.

## Integration Points
The header is shared by MUX implementation, MUX codec, IMEM runtime setup, WWAN session management, and MMIO capability selection.

## Risks
The struct definitions map closely to modem protocol framing. Packing, sizes, queue thresholds, or command IDs must remain consistent with CP firmware expectations.

## Test/Build Signals
Build signals show consistent declarations across MUX and codec. Runtime signals are successful open/close command exchange, correct protocol mode selection, and stable flow-control behavior.

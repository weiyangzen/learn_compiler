# Research: sources/linux/drivers/staging/rtl8723bs/include/rtw_mlme_ext.h

## Purpose
Defines the extended MLME engine that handles low-level 802.11 management frame exchange, channel plans, scan progress, authentication/association state, CAM/security entries, beacon generation, and MLME command/event handlers.

## Important APIs/Data Structures
Includes scan/auth/assoc timeout constants, dynamic mechanism flags, rate indexes, channel-plan enums, channel plan structures, IOT peer enum, scan-state enum, `mlme_handler`, `action_handler`, `ss_res`, `FW_Sta_Info`, `mlme_ext_info`, channel/P2P structures, `mlme_ext_priv`, many management helpers, CAM functions, station/rate update functions, event report functions, management frame issue functions, frame handlers (`OnAssocReq`, `OnBeacon`, `OnAction`, etc.), timers, addba processing, TSF correction, traffic watchdog, command handlers, C2H event header, and event code enum.

## Control Flow
The extension layer conducts active/passive scans across `channel_set`, issues probe/auth/assoc/beacon/action frames, processes incoming management frames via handler tables, updates association state, manages CAM entries and MACIDs, reports events to core MLME, and schedules timers for survey/link/SA query/addba behavior.

## Dependencies
Depends on rates, channel types, `rtw_cmd.h` scan constants, `wifi.h` management element structs, `sta_info.h`, `rtw_xmit.h`, `rtw_recv.h`, and adapter/MLME/security data.

## Integration Points
This is the low-level management-plane bridge between RX management dispatch, TX management frame generation, command handlers, AP mode, security CAM, regulatory channel plan, and HAL channel/bandwidth control.

## Risks
Large surface area with many timers and state fields. Management frames are untrusted and length-sensitive. Channel-plan and regulatory mistakes can scan/transmit illegally. CAM/MACID allocation must remain consistent with station lifetime.

## Test/Build Signals
Runtime signals include complete scan cycles, authentication/association, AP beacon/probe response behavior, action/BA handling, CAM programming, TSF correction, and timer-driven link checks.

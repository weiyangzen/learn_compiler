# Research: sources/linux/drivers/staging/rtl8723bs/hal/odm_DIG.c

## Purpose
Implements dynamic initial gain, false-alarm statistics, NHM/adaptivity, LPS gain adjustment, and CCK packet-detection threshold control.

## Important APIs/Data Structures
Key APIs are `odm_NHMCounterStatisticsInit`, `odm_NHMCounterStatistics`, `odm_NHMBBInit`, `odm_NHMBB`, `odm_AdaptivityInit`, `odm_Adaptivity`, `ODM_Write_DIG`, `odm_DigAbort`, `odm_DIGInit`, `odm_DIG`, `odm_DIGbyRSSI_LPS`, `odm_FalseAlarmCounterStatistics`, `odm_FAThresholdCheck`, `odm_ForbiddenIGICheck`, `odm_CCKPacketDetectionThresh`, and `ODM_Write_CCK_CCA_Thres`. It uses `struct dig_t`, `struct false_ALARM_STATISTICS`, and fields in `struct dm_odm_t`.

## Control Flow
Initialization seeds DIG bounds, NHM thresholds, adaptivity defaults, and current IGI. The watchdog reads NHM and false-alarm counters, then `odm_DIG` aborts during scan/disabled states, computes upper and lower IGI bounds from RSSI and BT state, adjusts IGI by false-alarm thresholds, clamps it, and writes BB IGI registers. Adaptivity computes EDCCA thresholds from bandwidth, RSSI, NHM state, and lower-bound search. LPS mode uses a simplified RSSI plus false-alarm adjustment.

## Dependencies
Includes `odm_precomp.h`; uses many BB registers from `odm_RegDefine11N.h`, `odm_interface.h`, and raw register names such as `rOFDM0_ECCAThreshold`.

## Integration Points
`ODM_DMInit` initializes this module, `ODM_DMWatchdog` calls normal or LPS DIG, and `rtl8723b_dm.c` can directly call `ODM_Write_DIG` in LPS paths.

## Risks
The mechanism is highly register-sensitive. Several thresholds are constants tuned for NIC/CE behavior. False-alarm counter reset/hold sequencing must match hardware expectations, and adaptivity can force EDCCA thresholds that affect throughput.

## Test/Build Signals
Build catches missing register definitions. Runtime signals include IGI changes tracking false alarms/RSSI, CCK CCA threshold writes, stable behavior during scan aborts, and no transmit hangs during adaptivity lower-bound search.

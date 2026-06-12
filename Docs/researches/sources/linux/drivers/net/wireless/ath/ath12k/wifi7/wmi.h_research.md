# Research: sources/linux/drivers/net/wireless/ath/ath12k/wifi7/wmi.h

## Purpose
This header declares Wi-Fi 7 WMI resource initialization functions for QCN9274 and WCN7850 hardware families.

## Important APIs/data structures
`ath12k_wifi7_wmi_init_qcn9274()` and `ath12k_wifi7_wmi_init_wcn7850()` both accept `struct ath12k_base *ab` and `struct ath12k_wmi_resource_config_arg *config`, then populate the config in their implementation file.

## Control flow
The header has no runtime flow. Hardware parameter tables select one of these functions through the `wmi_init` callback, and the common WMI startup path invokes it before sending resource configuration to firmware.

## Dependencies
It relies on callers having visible definitions or declarations for `struct ath12k_base` and `struct ath12k_wmi_resource_config_arg`. The implementation includes core headers that define the fields and target constants.

## Integration points
`hw.c` assigns QCN9274/IPQ-style hardware to `ath12k_wifi7_wmi_init_qcn9274()` and WCN7850/QCC2072-style hardware to `ath12k_wifi7_wmi_init_wcn7850()`. These functions are a critical bridge between hardware params and firmware resource negotiation.

## Risks
The header does not encode which chips should use which function; that mapping lives in `hw.c`. A hardware params row that selects the wrong WMI initializer could still compile but produce invalid firmware resource limits.

## Test/build signals
Build validates prototypes against `wmi.c`. Runtime startup should confirm the selected initializer produces firmware-accepted WMI resource configs.

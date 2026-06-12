# Research: sources/linux/include/linux/soc/qcom/smd-rpm.h

## Purpose
Defines Qualcomm SMD RPM resource constants and the write API used to send active/sleep state requests to the Resource Power Manager.

## Important APIs/Data Structures
State IDs are active and sleep. Resource type constants encode clocks, regulators, bus masters/slaves, memory, IPA, crypto, and other RPM resources as four-character values. Key constants encode enable/rate/state fields. `struct clk_smd_rpm_req` describes a key/nbytes/value request. `qcom_rpm_smd_write()` sends a resource request.

## Control Flow
A client builds RPM key/value records, selects active or sleep state, identifies resource type and ID, and writes the request through SMD RPM.

## Dependencies
Depends on little-endian fields, SMD RPM transport implementation, and Qualcomm RPM resource naming conventions.

## Integration Points
Clock, regulator, interconnect, and power drivers use this to vote resource settings through legacy Qualcomm RPM firmware.

## Risks
Resource and key constants are firmware ABI. Wrong state or ID can affect system-wide power resources. Buffer size must match packed request records.

## Test/Build Signals
Build signals are SMD RPM clients compiling. Runtime signals include successful RPM writes, expected clock/regulator state changes, and suspend behavior matching sleep-state votes.

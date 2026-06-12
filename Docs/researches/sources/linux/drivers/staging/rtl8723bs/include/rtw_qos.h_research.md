# Research: sources/linux/drivers/staging/rtl8723bs/include/rtw_qos.h

## Purpose
Defines minimal QoS private state for driver WMM/QoS options.

## Important APIs/Data Structures
`struct qos_priv` contains `qos_option`, a bitmask for options such as U-APSD, S-APSD, traffic streams, and block ack per the comment.

## Control Flow
MLME and association code set QoS option bits based on AP capabilities and local policy. TX classification and AP/station power-save behavior consult those options indirectly through station and MLME state.

## Dependencies
No includes or external declarations in this header. It is embedded in `struct mlme_priv`.

## Integration Points
Works with WMM parsing in `rtw_mlme_ext.h`, TX queue selection in `rtw_xmit.h`, and station QoS fields in `sta_info.h`.

## Risks
The bit meanings are not enumerated here, so callers must share implicit definitions elsewhere. A single bitmask can become ambiguous as features expand.

## Test/Build Signals
Runtime signals include correct WMM association behavior, QoS queue use, and U-APSD handling when negotiated.

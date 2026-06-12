# Research: sources/linux/include/linux/mailbox/exynos-message.h

## Purpose
Defines Exynos mailbox message metadata for doorbell and data channel types.

## Important APIs/Data Structures
Constants `EXYNOS_MBOX_CHAN_TYPE_DOORBELL` and `EXYNOS_MBOX_CHAN_TYPE_DATA` identify channel behavior. `struct exynos_mbox_msg` contains `chan_id` and `chan_type`.

## Control Flow
There is no local executable flow. Clients populate channel ID and type, and the Exynos mailbox driver dispatches the request to a doorbell or data channel.

## Dependencies
This header has no includes and uses only `unsigned int`.

## Integration Points
Used by Exynos mailbox client/controller code to agree on channel addressing and channel class.

## Risks
Invalid channel IDs or mismatched channel types can target the wrong mailbox path. The header does not encode payload data, so data channels require separate buffer conventions.

## Test/Build Signals
Build coverage comes from Exynos mailbox users. Runtime signals include correct doorbell delivery and data-channel routing for all valid channel IDs.

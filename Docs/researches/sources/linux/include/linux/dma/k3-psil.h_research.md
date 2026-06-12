# Research: sources/linux/include/linux/dma/k3-psil.h

## Purpose
This header defines TI K3 PSI-L endpoint configuration, used to describe packet streaming interface threads for UDMA-style DMA.

## Important APIs/Data Structures
`K3_PSIL_DST_THREAD_ID_OFFSET` separates destination thread IDs. `enum udma_tp_level` describes throughput levels. `enum psil_endpoint_type` classifies endpoint protocol types. `struct psil_endpoint_config` stores endpoint type, packet mode, channel mode, mapped channels, flow support, endpoint configuration flags, throughput level, and default flow settings.

## Control Flow
K3 DMA setup looks up or installs endpoint configuration for a named device/thread. `psil_set_new_ep_config()` lets a device provide endpoint configuration dynamically.

## Dependencies
It depends on device objects and the TI K3 PSI-L/UDMA routing implementation.

## Integration Points
Peripheral drivers and K3 UDMA glue use this contract to align DMA channel behavior with PSI-L endpoint capabilities.

## Risks
Incorrect packet/channel mode or flow metadata can produce malformed descriptors or lost packets. Source and destination thread ID handling must account for the destination offset.

## Test/Build Signals
Signals include K3 DMA builds, endpoint configuration lookup, packet-mode transfers, flow allocation, and dynamic endpoint registration through `psil_set_new_ep_config()`.

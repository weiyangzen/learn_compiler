# Research: sources/linux/include/linux/soc/ti/knav_dma.h

## Purpose
Defines TI Keystone Navigator DMA descriptor fields, configuration structures, and channel helper APIs.

## Important APIs/Data Structures
Descriptor masks cover packet length, protocol info, tags, EPIB, PS length/flags, return queue, buffer length, and error flags. Enums define TX priority, RX error mode, RX thresholds, and descriptor type. TX/RX/channel config structs configure channels. `struct knav_dma_desc` describes hardware descriptors. APIs open/close channels, get flow ID, and test device readiness; disabled builds return stubs.

## Control Flow
A client checks readiness, opens a named channel with configuration, maps/fills descriptors, submits or receives them through queue-manager paths, queries flow IDs, and closes the channel at teardown.

## Dependencies
Depends on DMA addresses, devices, queue manager integration, and `CONFIG_KEYSTONE_NAVIGATOR_DMA`.

## Integration Points
TI Keystone networking and packet accelerators use Navigator DMA channels and descriptors with QMSS queues.

## Risks
Descriptor bitfields and sizes are hardware ABI. Buffer mapping, return queue, and descriptor type must match channel direction. Disabled stubs require missing-provider handling.

## Test/Build Signals
Build signals include Navigator DMA enabled/disabled builds. Runtime signals include channel open success, valid flow ID, descriptor movement through queues, and clear error flags under load.

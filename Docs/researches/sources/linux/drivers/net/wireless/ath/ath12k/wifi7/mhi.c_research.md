# Research: sources/linux/drivers/net/wireless/ath/ath12k/wifi7/mhi.c

## Purpose
This file defines MHI controller configurations for Wi-Fi 7 PCI-attached QCN9274 and WCN7850-class devices. It describes the IPCR channels, event rings, buffer sizing, channel limits, and timeouts used by the common ath12k MHI layer.

## Important APIs/data structures
`ath12k_wifi7_mhi_channels_qcn9274` and `ath12k_wifi7_mhi_channels_wcn7850` define two IPCR channels each: channel 20 for host-to-device DMA and channel 21 for device-to-host DMA. QCN9274 uses 32 elements per channel, while WCN7850 uses 64.

`ath12k_wifi7_mhi_events_qcn9274` and `ath12k_wifi7_mhi_events_wcn7850` define a control event ring and a data event ring. The exported `ath12k_wifi7_mhi_config_qcn9274` and `ath12k_wifi7_mhi_config_wcn7850` structs bind channels/events with max channel count, timeout, bounce-buffer policy, and buffer length.

## Control flow
There is no active runtime code in this file. Hardware parameter tables reference the exported controller configs, and the MHI framework consumes those tables during device bring-up to allocate rings, configure channels, and manage event delivery.

## Dependencies
The file includes common `../mhi.h` and wifi7 `mhi.h`. It depends on Linux MHI types such as `struct mhi_channel_config`, `struct mhi_event_config`, and `struct mhi_controller_config`, DMA direction constants, and MHI doorbell/data type constants.

## Integration points
`hw.c` assigns `ath12k_wifi7_mhi_config_qcn9274` to QCN9274 hardware params and `ath12k_wifi7_mhi_config_wcn7850` to WCN7850/QCC2072 params. PCI bus wake/release in `pci.c` also interacts with the MHI device for WCN7850-class chips.

## Risks
Incorrect event ring indexes, channel numbers, element counts, or timeouts can break firmware communication during boot or runtime IPC. WCN7850 uses a shorter timeout and nonzero `buf_len`; those differences must match platform expectations. The event arrays are non-const `static struct`, so accidental mutation by future code would affect controller behavior.

## Test/build signals
Build validates MHI struct fields against the kernel MHI API. Runtime probe and firmware boot are the main signals: MHI channel startup, QMI/IPCR communication, suspend/resume wake handling, and absence of MHI timeout errors.

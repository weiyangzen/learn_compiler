# Research: sources/linux/include/linux/firmware/imx/dsp.h

## Purpose
This header defines the i.MX DSP IPC mailbox abstraction used to communicate with DSP firmware.

## Important APIs/Data Structures
`struct imx_dsp_chan` stores a channel id, private data, and mailbox channel. `struct imx_dsp_ops` supplies an RX callback. `struct imx_dsp_ipc` holds the device, ops, channel array, and private data. APIs include `imx_dsp_set_data`, `imx_dsp_ring_doorbell`, and `imx_dsp_free_channel`.

## Control Flow
Clients bind data to an IPC object, send notifications through mailbox doorbells, receive callbacks through `imx_dsp_ops`, and free mailbox channels on teardown.

## Dependencies
It includes device, types, and mailbox client headers.

## Integration Points
i.MX audio/DSP drivers, mailbox controller/client infrastructure, and firmware IPC handlers integrate through this header.

## Risks
Channel indexing is fixed by `DSP_MU_CHAN_NUM`. Incorrect doorbell channel or stale private data can misroute IPC messages.

## Test/Build Signals
Build signals are i.MX DSP IPC users and mailbox configurations. Runtime signals include mailbox channel allocation, doorbell delivery, RX callback execution, and driver remove cleanup.

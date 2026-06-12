# Research: sources/linux/drivers/firmware/imx/imx-dsp.c

## Purpose
Implements host-side mailbox doorbell IPC for i.MX DSP firmware clients.

## Important APIs/data structures
Exports `imx_dsp_ring_doorbell()`, `imx_dsp_request_channel()`, and `imx_dsp_free_channel()`. Uses `struct imx_dsp_ipc` and channel entries from `linux/firmware/imx/dsp.h`.

## Control flow
Probe inherits the parent OF node, allocates an IPC object, and requests named mailbox channels `txdb0`, `txdb1`, `rxdb0`, and `rxdb1`. RX callbacks dispatch channel 0 to `handle_reply`, other logical channel to `handle_request`, then ring a response doorbell.

## Dependencies
Uses platform driver infrastructure, mailbox client APIs, device tree inheritance, and firmware/imx DSP client callbacks.

## Integration points
Built-in platform driver named `imx-dsp`. Other drivers use the exported API to signal the DSP and manage mailbox channels.

## Risks
Callback operations must be installed by clients before messages arrive. Error unwinding frees previously acquired channels and names, but runtime clients must avoid invalid channel indices.

## Test/build signals
Built with `CONFIG_IMX_DSP`. Runtime signal is `NXP i.MX DSP IPC initialized` and successful mailbox channel requests.

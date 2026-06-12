# Research: sources/linux/drivers/ssb/bridge_pcmcia_80211.c

## Purpose
This file registers a PCMCIA bridge driver for Broadcom 43xx-style wireless cards that expose an SSB bus through PCMCIA memory windows.

## Important APIs/Data Structures
`ssb_host_pcmcia_tbl` lists PCMCIA manufacturer/card IDs. `ssb_host_pcmcia_driver` supplies probe, remove, suspend, and resume callbacks. The SSB-facing entry points are `ssb_host_pcmcia_init()` and `ssb_host_pcmcia_exit()`.

## Control Flow
Probe allocates an `ssb_bus`, requests and maps a 16-bit PCMCIA memory window of `SSB_CORE_SIZE`, checks IRQ availability, enables the PCMCIA device, and registers the SSB bus through `ssb_bus_pcmciabus_register()`. Remove unregisters the bus, disables the PCMCIA device, and frees the bus object. Optional PM callbacks forward suspend/resume to `ssb_bus_suspend()` and `ssb_bus_resume()`.

## Dependencies
The file depends on the PCMCIA core, SSB PCMCIA host support, SSB private registration helpers, and standard memory allocation. It is compiled when `CONFIG_SSB_PCMCIAHOST` pulls it through the Makefile.

## Integration Points
`main.c` calls `ssb_host_pcmcia_init()` after registering the SSB bus type and calls the exit function during SSB unload. The file hands discovered PCMCIA-backed SSB buses to `main.c`, while lower-level PCMCIA bus operations live in `pcmcia.c`.

## Risks
Probe has several hardware setup points that can fail independently: window request, page mapping, missing IRQ, PCMCIA enable, or SSB bus registration. Error paths must avoid leaking the allocated `ssb_bus` or leaving the device enabled. PM forwarding assumes `dev->priv` remains valid.

## Test/Build Signals
Build with `CONFIG_SSB_PCMCIAHOST` and optionally `CONFIG_PM`. Runtime checks include matching listed PCMCIA cards, successful window mapping, SSB core scan, suspend/resume propagation, remove cleanup, and graceful failure when IRQ or window setup is unavailable.

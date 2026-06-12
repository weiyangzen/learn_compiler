# Research: sources/linux/include/uapi/linux/gsmmux.h

## Purpose
This header defines the ioctl ABI for the GSM 07.10 / 27.010 line-discipline multiplexer. It describes basic and extended mux configuration, network DLCI setup, and per-DLCI tuning.

## Important APIs and Data Structures
`struct gsm_config` configures framing mode, initiator role, timers, N1/N2/K, encoding, adaptation, and flags such as `GSM_FL_RESTART`. `struct gsm_netconfig` binds a DLCI to a network interface. `struct gsm_config_ext` and `struct gsm_dlci_config` add extended options and per-channel settings. `GSMIOC_*` macros define get/set config, enable/disable net, get-first, and DLCI config ioctls.

## Control Flow
A serial line is placed under the GSM mux discipline, user space reads or writes mux configuration, enables network or DLCI channels, and optionally adjusts extended and per-DLCI parameters. Disabling network mode tears down the net integration.

## Dependencies
It includes `<linux/const.h>`, `<linux/if.h>`, `<linux/ioctl.h>`, and `<linux/types.h>` for flags, interface naming, ioctl encoding, and fixed-width fields.

## Integration Points
The definitions integrate with tty line discipline code, modem-management tools, and optional network devices created for multiplexed DLCIs.

## Risks
Timer, frame-size, and DLCI settings must match the peer modem. Incorrect restart or network settings can disrupt active channels. `IFNAMSIZ` ties network configuration to Linux interface-name limits.

## Test and Build Signals
Build signals include tty and modem tools compiling against the header. Runtime signals include successful get/set config, DLCI creation, data transfer over mux channels, network interface creation, and clean disable behavior.

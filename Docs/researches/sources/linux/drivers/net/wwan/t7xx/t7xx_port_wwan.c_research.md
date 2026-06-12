# Research: sources/linux/drivers/net/wwan/t7xx/t7xx_port_wwan.c

## Purpose
This file implements t7xx logical ports exposed through the Linux WWAN port character-device API. It handles WWAN port start/stop, TX fragmentation for fastboot and control-style ports, RX delivery, port creation/removal, and modem-driven channel enable/disable.

## Important APIs/data structures
The exported operations object is `wwan_sub_port_ops`. WWAN port callbacks are `t7xx_port_wwan_start`, `t7xx_port_wwan_stop`, and `t7xx_port_wwan_tx`. Helper paths include `t7xx_port_fastboot_tx`, `t7xx_port_ctrl_tx`, `t7xx_port_wwan_create`, and channel enable/disable callbacks. Per-port state is stored in `struct t7xx_port`, especially `usage_cnt`, `chan_enable`, and `wwan.wwan_port`.

## Control flow
Init creates fastboot, ADB, and MIPC ports immediately; AT/MBIM-like ports are created when modem state reaches ready. Opening a WWAN port increments usage and rejects concurrent opens. TX rejects disabled channels, sends fastboot data as raw chunks sized by CLDMA MTU, or clones frag-list segments and sends CCCI-framed SKBs for normal control-style ports. RX drops packets when the port is unopened or disabled, otherwise passes them to `wwan_port_rx`.

## Dependencies
It depends on Linux WWAN port APIs, SKB allocation/cloning, atomic counters, bitfields, netdevice headers, and t7xx port/proxy/FSM helpers.

## Integration points
The port proxy calls these operations for AT, MBIM, ADB, MIPC, and fastboot ports. The WWAN core creates character devices and invokes the callbacks. Modem state notifications decide when normal WWAN ports appear.

## Risks
`skb_clone` is not checked for allocation failure before dereference, so memory pressure would be a sensitive path. Disabled channels reject TX and drop RX, making port enumeration ordering important. Fastboot raw TX consumes the original SKB even if an intermediate chunk send fails.

## Test/build signals
Signals include WWAN character devices appearing for expected port types, exclusive open behavior, successful AT/MBIM write/read paths, fastboot chunking at CLDMA MTU, RX drops before open/enable, and cleanup through `wwan_remove_port`.

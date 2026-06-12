# Research: sources/linux/drivers/net/wan/fsl_ucc_hdlc.c

## Purpose
`fsl_ucc_hdlc.c` implements a generic HDLC netdevice over Freescale QUICC Engine UCC Fast hardware. It initializes UCC/TDM resources, sets up QE parameter RAM and buffer descriptor rings, handles TX/RX through NAPI, supports selected HDLC encodings/parities, and provides platform driver probe/remove plus PM suspend/resume.

## Important APIs and Data Structures
The main state type is `struct ucc_hdlc_private` from `fsl_ucc_hdlc.h`. The implementation also uses `struct ucc_tdm_info`, `struct ucc_fast_info`, `struct ucc_fast_private`, QE buffer descriptors, coherent data buffers, UCC parameter RAM, NAPI, and generic HDLC device callbacks.

Important functions include `uhdlc_init()` for hardware/resource setup, `ucc_hdlc_tx()` for TX descriptor filling, `hdlc_tx_done()` and `hdlc_rx_done()` for completion processing, `ucc_hdlc_poll()` and `ucc_hdlc_irq_handler()`, WAN ioctl handling, open/close, attach, suspend/resume, memory cleanup, I/O mapping helpers, and platform probe/remove.

## Control Flow
Probe parses `cell-index`, RX/TX clock names, register resources, IRQ, optional TDM/loopback/HDLC-bus properties, optional address mask, and TDM SI/SIRAM mappings. `uhdlc_init()` configures UCC Fast settings, optional loopback or bus mode, TDM SI, QE commands, BD rings, MURAM parameter RAM, RIPTR/TIPTR scratch allocations, CRC parameters, HDLC address filtering, and coherent RX/TX buffers. Probe then allocates an HDLC netdevice, sets netdev ops, attach/xmit callbacks, NAPI, and registers the device.

Open requests the UCC IRQ, issues QE init commands, enables RX/TX, enables the TDM port if used, attaches the netdevice, enables NAPI, starts the queue, and calls `hdlc_open()`. IRQ handling masks UCC RX/TX events and schedules NAPI. Poll reclaims TX descriptors, consumes RX descriptors up to budget, re-enables interrupts on completion, and updates network stats. Close stops NAPI, issues graceful TX stop and close-RX commands, disables TDM/UCC, frees IRQ, stops the queue, and closes generic HDLC. Suspend/resume preserve UCC registers, parameter RAM, clock mux settings, rings, and restart active hardware.

## Dependencies
The file depends on QE/UCC Fast/TDM APIs, MURAM allocation, big-endian MMIO accessors, OF address/IRQ parsing, DMA coherent allocation, generic HDLC, NAPI, platform driver infrastructure, and the constants/structs in `fsl_ucc_hdlc.h`.

## Integration Points
Device tree compatible `fsl,ucc-hdlc` binds the platform driver. Generic HDLC integration is via `alloc_hdlcdev()`, `register_hdlc_device()`, `hdlc_start_xmit()`, `hdlc_ioctl()`, and `hdlc_type_trans()`. QE integration uses `ucc_fast_init/free/enable/disable`, `qe_issue_cmd()`, `qe_muram_alloc/free()`, `qe_setbrg()`, `ucc_tdm_init()`, and SI clock mappings.

## Risks
The driver has many hardware resource lifetimes: coherent BD memory, coherent data buffers, MURAM parameter RAM, scratch pointers, IRQs, netdev/NAPI, and optional TDM mappings. Error paths and remove must free the same set in reverse order. TX copies skb data into fixed coherent buffers and assumes frame sizes fit `MAX_RX_BUF_LENGTH`; raw HDLC prepends a two-byte header and PPP verifies its expected header. PM resume rebuilds rings and parameter RAM, so stale skb state or lost hardware state can cause packet loss.

Visible build hazards include duplicate assignments/declarations in `uhdlc_init()`, duplicate `hdlc_device *hdlc` in `hdlc_rx_done()`, duplicate `kmalloc_obj()` assignment in suspend, and a possibly incomplete remove path that does not visibly unregister/free the netdev before freeing private state. Compilation and static analysis are important for this file.

## Test and Build Signals
Build signals are `module_platform_driver(ucc_hdlc_driver)`, OF match `fsl,ucc-hdlc`, and PM ops under `CONFIG_PM`. Runtime signals include successful probe with valid clocks and `cell-index`, TDM optional mapping, HDLC attach validation, packet TX/RX stats, NAPI interrupt masking/unmasking, clean open/close, TX timeout logging, and suspend/resume while the interface is up.

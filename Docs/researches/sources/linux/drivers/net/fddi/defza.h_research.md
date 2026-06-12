# Research: sources/linux/drivers/net/fddi/defza.h

## Purpose

`defza.h` is the hardware definition and private-state header for the DEC FDDIcontroller 700/700-C driver in `defza.c`. It describes the DEFZA memory-mapped register layout, interrupt/status/control bits, command and unsolicited rings, RMC transmit and host receive rings, SMT rings, command-buffer layouts, packet request header bits, configurable ring sizes, and `struct fza_private`.

The header is specific to the DEFZA TC adapter and the DEC FDDIcontroller 700 Port Specification.

## Important APIs and Data Structures

- Register definitions: `FZA_REG_BASE`, `FZA_REG_RESET`, `FZA_REG_INT_EVENT`, `FZA_REG_STATUS`, `FZA_REG_INT_MASK`, `FZA_REG_CONTROL_A`, `FZA_REG_CONTROL_B`, and `struct fza_regs`.
- Status helpers: `FZA_STATUS_GET_DLU`, `FZA_STATUS_GET_LINK`, `FZA_STATUS_GET_STATE`, `FZA_STATUS_GET_HALT`, and `FZA_STATUS_GET_TEST`.
- Interrupt and control bit definitions: `FZA_EVENT_*`, `FZA_MASK_*`, `FZA_MASK_NORMAL`, `FZA_CONTROL_A_*`, and `FZA_CONTROL_B_*`.
- Ring descriptors: `struct fza_ring_cmd`, `struct fza_ring_uns`, `struct fza_ring_rmc_tx`, `struct fza_ring_hst_rx`, and `struct fza_ring_smt`.
- Command buffers: `struct fza_cmd_init`, `struct fza_cmd_cam`, `struct fza_cmd_param`, `struct fza_cmd_modprom`, `struct fza_cmd_setchar`, `struct fza_cmd_rdcntr`, `struct fza_cmd_status`, and `union fza_cmd_buf`.
- Packet data helpers: `struct fza_buffer_tx`, `struct fza_fddihdr`, PRH constants `FZA_PRH0_*`, `FZA_PRH1_*`, and `FZA_PRH2_NORMAL`.
- Driver-private state: `struct fza_private`, holding MMIO pointers, RX skb/DMA arrays, ring pointers and indices, synchronization primitives, queue state, net stats, interrupt counters, and link parameter defaults.

## Control Flow

This header encodes the states and ownership rules that drive `defza.c`. Commands are posted by checking `FZA_RING_OWN_HOST`, writing a command buffer, then handing the ring descriptor to the adapter with `FZA_RING_OWN_FZA | command`. RX descriptors are returned to the adapter with `FZA_RING_OWN_FZA`, while RMC transmit ownership uses the reversed `FZA_RING_TX_OWN_RMC` and `FZA_RING_TX_OWN_HOST` values.

Status flow is based on `FZA_STATE_RESET`, `FZA_STATE_UNINITIALIZED`, `FZA_STATE_INITIALIZED`, `FZA_STATE_RUNNING`, `FZA_STATE_MAINTENANCE`, and `FZA_STATE_HALTED`. `defza.c` reads these states through `FZA_STATUS_GET_STATE()` and chooses reset, INIT, PARAM, RX initialization, queue wake, or halt recovery actions.

Compile-time guard flow enforces valid `FZA_RING_RX_SIZE` and `FZA_RING_TX_MODE` values. `FZA_RING_TX_SIZE` then derives the actual transmit ring size used by the C file.

## Dependencies

- The header includes `<linux/compiler.h>`, `<linux/if_fddi.h>`, `<linux/spinlock.h>`, `<linux/timer.h>`, and `<linux/types.h>`.
- `struct fza_private` depends on kernel declarations for `struct device`, `struct sk_buff`, `dma_addr_t`, `spinlock_t`, `wait_queue_head_t`, `struct timer_list`, and `struct net_device_stats`.
- `struct fza_fddihdr` embeds `struct fddihdr` from Linux FDDI headers.
- `defza.c` supplies the configured values for `FZA_RING_TX_MODE` and `FZA_RING_RX_SIZE` before including this header.

## Integration Points

- `defza.c` uses this header to map `fp->regs`, `fp->ring_cmd`, `fp->ring_uns`, and ring pointers returned by INIT.
- Linux networking integration is visible through `struct net_device_stats`, skb arrays, and `struct fddihdr`.
- DMA integration depends on `FZA_RX_BUFFER_SIZE`, shifted receive buffer address fields in `struct fza_ring_hst_rx`, 512-byte TX packet memory fragments, and ownership bits.
- Firmware command integration depends on the exact layout of `union fza_cmd_buf` and the INIT/PARAM/MODCAM/MODPROM command records.
- Interrupt integration depends on the event/mask bits and the normal mask value that excludes reserved, DLU, parity, and NXM sources.

## Risks

- The ring and command structures are hardware-visible MMIO layouts. Any field-size, ordering, or padding change can break adapter communication.
- `FZA_RING_RX_SIZE` and `FZA_RING_TX_MODE` are controlled by preprocessor definitions in the C file. The header assumes they are defined before inclusion.
- Ownership constants differ between normal rings and RMC transmit rings. Confusing `FZA_RING_OWN_*` with `FZA_RING_TX_OWN_*` would invert ownership.
- RX descriptor address fields store shifted DMA addresses, so buffer alignment and DMA address range constraints are part of the ABI.
- `struct fza_private` combines hardware pointers, ring indices, synchronization state, statistics, and configuration. Changes to it affect probe, IRQ, RX, TX, open, close, and reset paths.

## Test and Build Signals

- Build signals include successful inclusion by `defza.c`, no preprocessor errors from ring-size guards, and type availability for all embedded kernel structures.
- Runtime signals tied to this header include valid reads of reset/status/control registers through `struct fza_regs`, successful INIT command buffer parsing, correct ring ownership transitions, functioning RX/TX descriptor cycling, and meaningful state/link/halt values from the status helper macros.
- Any modifications should be validated with at least compile coverage and, ideally, hardware or emulator coverage through reset, INIT, PARAM, RX, TX, SMT, unsolicited-event, and halt-recovery paths.

# Research: sources/linux/drivers/net/can/mscan/mscan.h

## Purpose
`mscan.h` defines the MSCAN hardware register layout, bit masks, controller variants, bittiming helpers, private driver state, and generic MSCAN helper prototypes.

## Important APIs/data structures
The header contains register bit definitions for control, receiver flags/enables, transmitter flags/enables, abort controls, acceptance filters, error states, and identifier encoding. `struct mscan_regs` maps the MSCAN register block, with conditional padding for MPC5xxx layout. `struct mscan_priv` embeds `struct can_priv`, stores variant type, flags, register base, clocks, shadow interrupt state, TX priority/accounting fields, TX queue entries, and NAPI. Public helper prototypes are `alloc_mscandev()`, `register_mscandev()`, and `unregister_mscandev()`.

## Control flow
The platform driver allocates a netdevice through `alloc_mscandev()`, then fills `struct mscan_priv` fields declared here. The core driver uses the register layout and masks to transition between init/sleep/normal/poweroff modes, encode/decode frame IDs and payload, manage interrupt enables, and report CAN error states.

## Dependencies
The header depends on Linux clock and types headers. When `CONFIG_PPC` is enabled it defines `MSCAN_FOR_MPC5XXX`, altering clock-source constants and inserting reserved fields into the register map.

## Integration points
Included by both `mscan.c` and `mpc5xxx_can.c`. It is the local ABI between generic MSCAN logic and SoC glue, especially for `struct mscan_priv` and variant constants `MSCAN_TYPE_MPC5200`/`MSCAN_TYPE_MPC5121`.

## Risks
The register struct is packed and hardware-layout sensitive; incorrect reserved padding would shift every register access. The `MSCAN_REGION` macro uses `sizeof(struct mscan)`, but the visible register type is `struct mscan_regs`; edits should verify whether this macro is used or stale. Bitfield helpers assume specific S12/MPC5xxx ID and data register ordering.

## Test/build signals
Header changes should compile both MSCAN source files on PowerPC configs. Runtime validation comes indirectly from correct register access: mode transitions, filter programming, TX/RX data placement, and error counter reads.

# Research: sources/linux/drivers/net/ethernet/brocade/bna/bfi.h

## Purpose

`bfi.h` defines common Brocade Firmware Interface wire formats shared by IOC, MSGQ, flash, and message-class routing. It is a packed ABI header between host driver and adapter firmware.

## Important APIs/Data Structures

Core message structures include `struct bfi_mhdr`, `struct bfi_mbmsg`, `struct bfi_msgq_mhdr`, DMA address wrappers `union bfi_addr_u` and `struct bfi_alen`, IOC request/reply structures, firmware image metadata, MSGQ config/doorbell/copy structures, and flash request/reply structures. Important enums include `enum bfi_mclass`, `enum bfi_asic_gen`, `enum bfi_asic_mode`, IOC H2I/I2H opcodes, `enum bfi_ioc_state`, MSGQ H2I/I2H opcodes, and flash opcodes. Macros such as `bfi_h2i_set()`, `bfi_i2h_set()`, `BFA_I2HM()`, and `bfi_msgq_mhdr_set()` encode message direction and identity.

## Control Flow

The header does not execute control flow, but it defines the message states and layouts used by the C files. `bfa_ioc_ct.c` reads/writes `enum bfi_ioc_state` and firmware image headers. `bfa_msgq.c` sends `BFI_MSGQ_H2I_INIT_REQ`, handles I2H doorbells, and responds to command-copy requests. `bna_enet.c` uses `bfi_msgq_mhdr_set()` indirectly through ENET command structures from `bfi_enet.h`.

## Dependencies

The file includes `bfa_defs.h` for status, manufacturing, size, and Ethernet constants. It is included by `bfa_msgq.h`, `bfa_msgq.c`, `bfa_ioc_ct.c`, `bfi_cna.h`, `bfi_enet.h`, and indirectly by `bna.h`.

## Integration Points

This is the common protocol spine for the subset. `bfi_reg.h` provides register locations that carry many mailbox messages defined here. MSGQ and ENET code depend on `BFI_MC_MSGQ`, `BFI_MC_ENET`, packed headers, queue entry sizes, and opcode mapping. Flash and CEE modules outside this file set also share the message class namespace.

## Risks

Because structures are `__packed`, field ordering, width, and endian conversion are critical. `BFA_I2HM()` assumes firmware-to-host opcodes are host opcodes plus 128. Incorrect message class registration can dispatch a valid message to the wrong module. Firmware image and IOC state constants are used across host/firmware ownership paths, so incompatible changes can break boot or failover.

## Test/Build Signals

Build signals are absence of structure-size, enum, or macro mismatches in users. Runtime signals include successful IOC enable/disable replies, MSGQ init and doorbells, valid firmware heartbeat parsing, and flash/MSGQ command replies with expected opcodes. ABI checks should verify packed sizes for mailbox, large-message, IOC, and MSGQ structures against firmware documentation or known working hardware.

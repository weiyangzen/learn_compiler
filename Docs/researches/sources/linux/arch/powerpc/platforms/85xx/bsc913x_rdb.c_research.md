# Research: sources/linux/arch/powerpc/platforms/85xx/bsc913x_rdb.c

## Purpose
This board file supports the Freescale BSC9131 RDB. It is a thin wrapper around generic 85xx infrastructure with local MPIC initialization and a board banner.

## Important APIs/Data Structures
The key routines are `bsc913x_rdb_pic_init()` and `bsc913x_rdb_setup_arch()`, with the board identity expressed through `define_machine(bsc9131_rdb)`.

## Control Flow
IRQ setup allocates and initializes an MPIC similarly to the QDS file. Architecture setup only emits progress and a board-info message. Device publication is delegated through `machine_device_initcall(..., mpc85xx_common_publish_devices)`, and interrupt retrieval goes through `mpic_get_irq`.

## Dependencies
Depends on MPIC, shared 85xx publish-device support, and the generic 85xx machine framework.

## Integration Points
Targets `fsl,bsc9131rdb` device trees and plugs into the common 85xx device-publication path.

## Risks
The board file is intentionally sparse, so almost all hardware assumptions are pushed into shared 85xx code, firmware, and device tree descriptions.

## Test/Build Signals
Build signals are the machine descriptor and MPIC/device-publication linkage. Runtime indicators are successful MPIC initialization and board banner output.

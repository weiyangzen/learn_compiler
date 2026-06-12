# Research: sources/linux/drivers/mtd/nand/raw/bcm47xxnflash/bcm47xxnflash.h

## Purpose
This header defines the private driver state and init prototype for the BCM47XX BCMA NAND flash driver. It is shared between the platform-driver wrapper and the BCM4706 operation implementation.

## Important APIs and Data Structures
`struct bcm47xxnflash` stores the BCMA ChipCommon pointer, embedded `nand_chip`, current legacy NAND command, current page and column, and an 8-byte ID cache used by the non-standard BCM4706 READID flow. It also defines `pr_fmt` for module-prefixed logging.

The only function prototype is `bcm47xxnflash_ops_bcm4706_init(struct bcm47xxnflash *b47n)`, implemented by `ops_bcm4706.c`.

## Control Flow
`main.c` allocates `struct bcm47xxnflash`, initializes NAND controller data, fills `cc`, and calls the BCM4706 init function when the BCMA chip ID matches. `ops_bcm4706.c` then installs legacy NAND callbacks and uses the state fields to track command context across `cmdfunc`, `read_byte`, `read_buf`, and `write_buf`.

## Dependencies
The header depends on MTD and raw NAND headers. The `struct bcma_drv_cc` type is supplied indirectly by C files that include BCMA headers before using the member.

## Integration Points
It is the local contract between `main.c` and `ops_bcm4706.c`. The embedded `nand_chip` integrates with the raw NAND core, while `cc` integrates with BCMA ChipCommon register access.

## Risks
The state is command-oriented legacy NAND state, not an `exec_op` implementation. Incorrect updates to `curr_command`, `curr_column`, or `curr_page_addr` can corrupt subsequent reads/writes. The ID cache size limits READID data to eight bytes.

## Test and Build Signals
Build signals include successful compilation of both directory C files and resolution of `bcm47xxnflash_ops_bcm4706_init`. Runtime signals include successful BCMA platform probe, `nand_scan()` through the installed legacy callbacks, and correct READID data returned from `id_data`.

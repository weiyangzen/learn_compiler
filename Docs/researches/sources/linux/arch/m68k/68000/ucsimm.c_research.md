# Research: sources/linux/arch/m68k/68000/ucsimm.c

## Purpose
Handles UCSIMM/UCDIMM-specific boot environment discovery and command-line injection through boot standard callbacks.

## Important APIs/Data Structures
Defines `init_ucsimm()`. Uses bootstd callback wrappers `_bsc0` and `_bsc1` to obtain `getserialnum()`, `gethwaddr()`, and `getbenv()`.

## Control Flow
At init time the function logs the board serial string and MAC address, queries boot environment variable `APPEND`, and either copies that string into the kernel command buffer or clears the command line if the variable is absent.

## Dependencies
Depends on `asm/bootstd.h` callback ABI, `strscpy()`, DragonBall register headers, and hook installation by `m68328.c`.

## Integration Points
Used by both `CONFIG_UCSIMM` and `CONFIG_UCDIMM` via `config_BSP()`. It is the path that turns board firmware environment into Linux boot arguments for these modules.

## Risks
The function trusts external firmware callbacks and the meaning of `APPEND`. If the callback ABI changes or the environment string exceeds expectations, boot parameters may be lost or truncated. Logging early board identity also assumes those callbacks are safe during init.

## Test/Build Signals
Linked only for UCSIMM/UCDIMM builds per the local Makefile. Validation is correct early logging and expected kernel command line contents on those boards.

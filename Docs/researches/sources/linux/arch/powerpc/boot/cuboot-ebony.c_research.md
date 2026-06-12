# Research: sources/linux/arch/powerpc/boot/cuboot-ebony.c

## Purpose
This wrapper provides old-U-Boot compatibility for Ebony boards by forwarding firmware MAC addresses and generic cuboot state into the shared Ebony board initializer.

## Important APIs / Data Structures
The file stores a local `bd_t bd` and uses `platform_init()` as its only runtime entrypoint. It delegates to `ebony_init(&bd.bi_enetaddr, &bd.bi_enet1addr)`.

## Control Flow
`platform_init()` runs `CUBOOT_INIT()` and then immediately transfers control to the shared Ebony initializer, which is responsible for FDT and console initialization and later fixups.

## Dependencies
It depends on `44x.h`, `cuboot.h`, `ppcboot.h`, and the implementation of `ebony_init()`.

## Integration Points
Like `cuboot-bamboo.c`, this file is a board-specific shim that connects old firmware data layout to a shared 44x board-support function.

## Risks
The thin-wrapper design means there is little local logic to validate; a mismatch in board-info fields or initializer expectations would surface as wrong MAC addresses or failed board setup.

## Test / Build Signals
Build signal is successful linkage with the shared Ebony implementation. Runtime signals mirror the shared initializer behavior on Ebony hardware.

# Research: sources/linux/arch/sh/include/mach-kfr2r09/mach/partner-jet-setup.txt

## Purpose
Captures a board bring-up script for `mach-kfr2r09` ROM or JTAG boot flows. The file documents and encodes the order of watchdog, MMU, clock, bus, SDRAM, and cache register programming before control transfers to the kernel image.

## Important APIs/Data Structures
- Script directive `EW 0xa4520004, 0xa507`.
- Script directive `ED 0xff00001c, 0x00000800`.
- Script directive `ED 0xff000010, 0x00000004`.
- Script directive `ED 0xff800020, 0xa5a50001`.
- Script directive `ED 0xfec10000, 0x0000001b`.
- Script directive `ED 0xa4150004, 0x00000050`.
- Script directive `ED 0xa4150000, 0x91053508`.
- Script directive `WAIT 1`.

## Control Flow
The script is linear. It emits operator guidance with `LIST`, writes hardware registers with `EW` or `ED`, pauses with `WAIT`, optionally performs verification reads such as `DD`, and leaves the board in the state expected by the paired `romimage.h` assembly wrapper.

## Dependencies
- Depends on the external Partner-Jet style debugger command language.
- Assumes the SH board register map and boot medium layout embedded in the literal addresses.

## Integration Points
- Included textually by the matching `mach/.../romimage.h` assembler branch.
- Used during low-level board bootstrap before Linux C code executes.

## Risks
Every constant here is hardware-facing. A wrong address, ordering mistake, or stale SDRAM timing value can prevent boot entirely or create failures that only appear much later when caches or memory traffic increase.

## Test/Build Signals
- Primary signal is a successful RAM or flash boot on the target board.
- The human-readable `LIST` lines act as the only built-in progress reporting during debugger-driven bring-up.

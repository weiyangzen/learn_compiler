# Research: sources/linux/arch/m68k/emu/nfblock.c

## Purpose
This file implements an ARAnyM NatFeat-backed block driver. It enumerates XHDI-style NatFeat disks, registers a Linux block major, and forwards BIO segments to emulator callbacks.

## Important APIs/Data Structures
- `nfhd_read_write()` and `nfhd_get_capacity()`: thin NatFeat RPC wrappers.
- `struct nfhd_device`: per-disk state containing NatFeat ID, geometry, block size shift, and `gendisk`.
- `nfhd_submit_bio()`: block I/O submission path that translates BIO segments into NatFeat read/write calls.
- `nfhd_getgeo()`: legacy geometry provider.
- `nfhd_init_one()`: allocates and registers one discovered disk.
- `nfhd_init()` / `nfhd_exit()`: module init/exit for driver registration and cleanup.

## Control Flow
Module init resolves the `XHDI` feature, registers a block major, and iterates device IDs 8 through 23, probing capacity via NatFeat. Each successful probe goes through `nfhd_init_one()`, which validates block size, allocates a `gendisk`, sets capacity, and adds it to the system plus the local linked list. I/O reaches `nfhd_submit_bio()`, which walks BIO segments and issues `nfhd_read_write()` requests using sector and block-size shifts. Exit tears down every registered disk and unregisters the block major.

## Dependencies
The file depends on the NatFeat base layer in `natfeat.c`, Linux block-layer APIs, and physical-address translation for BIO segment buffers.

## Integration Points
This driver is the emulator-side storage bridge. It depends on `natfeat.o` for feature discovery and exports standard Linux block devices to the rest of the system.

## Risks
The BIO path assumes all NatFeat I/O succeeds; return codes from `nfhd_read_write()` are ignored. Geometry and block-size handling are also minimal, with only power-of-two block sizes accepted.

## Test/Build Signals
- Built when `CONFIG_NFBLOCK` is enabled.
- Runtime validation includes a registered `nfhd` block major, `nfhdX` disks in the system, and successful read/write traffic through the emulator backend.
- No self-tests are included.

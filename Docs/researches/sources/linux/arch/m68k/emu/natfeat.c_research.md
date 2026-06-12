# Research: sources/linux/arch/m68k/emu/natfeat.c

## Purpose
This file is the core ARAnyM Native Features integration layer. It exposes the low-level `nf_call` trap, provides safe feature lookup, logging to emulator stderr, and a NatFeat-backed poweroff hook.

## Important APIs/Data Structures
- Inline assembly symbols `nf_get_id_phys` and `nf_call`: trap-based NatFeat entry points with exception-table fallbacks returning zero.
- `nf_get_id()`: safe wrapper that copies feature names into directly addressable memory before lookup.
- `nfprint()`: formatted NatFeat stderr logger using `NF_STDERR`.
- `nf_poweroff()`: calls `NF_SHUTDOWN` if present.
- `nf_init()`: boot-time probe that prints NatFeat version/name and registers the poweroff hook.

## Control Flow
`nf_init()` checks for `NF_VERSION`, reads the NatFeat version, looks up `NF_NAME`, copies the emulator name into a local buffer, prints a discovery banner, and registers `nf_poweroff()` as the platform power-off callback. Other emulation drivers call `nf_get_id()` and `nf_call()` directly for their own feature IDs.

## Dependencies
The file depends on the NatFeat ABI defined by the emulator, the kernel reboot/poweroff hook registration API, and physical-address translation through `virt_to_phys()`.

## Integration Points
This is the foundation for `nfblock.c`, `nfcon.c`, and `nfeth.c`, all of which call into `nf_call()` using feature IDs resolved through `nf_get_id()`. It also contributes a machine power-off path.

## Risks
The ABI requires physically addressable buffers, so the wrapper carefully avoids vmalloc-backed strings; that constraint applies to all NatFeat callers. Feature absence is common and represented as zero IDs, so higher layers must tolerate missing services gracefully.

## Test/Build Signals
- Built unconditionally in the emu directory and expected to run only under a NatFeat-capable emulator.
- Runtime signals include the `"NatFeats found"` boot message and successful poweroff integration.
- No self-tests exist.

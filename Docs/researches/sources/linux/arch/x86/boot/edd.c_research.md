# Research: sources/linux/arch/x86/boot/edd.c

## Purpose
Collects BIOS Enhanced Disk Drive (EDD) metadata and optional MBR signatures for boot disks. The results are stored in `boot_params` so the main kernel can reason about BIOS disk identities later.

## Important APIs/Data Structures
- `read_mbr` performs a legacy INT 13h read of the first sector from a given BIOS device number.
- `read_mbr_sig` validates the MBR signature and extracts the 32-bit disk signature into caller storage.
- `get_edd_info` queries BIOS EDD parameter and extension data for a single drive.
- `query_edd` walks BIOS drive numbers and fills `boot_params.eddbuf`/`edd_mbr_sig_buffer`.

## Control Flow
When EDD support is configured, setup code calls `query_edd`. It iterates candidate BIOS devices, asks `get_edd_info` for EDD structures, and, where possible, reads the first sector to capture the MBR signature. Heap availability is checked before allocating the temporary MBR buffer, and all gathered results are written into fixed `boot_params` arrays for later use.

## Dependencies
Depends on `boot.h`, `linux/edd.h`, string helpers, BIOS register initialization from `regs.c`, and INT 13h services supplied by firmware.

## Integration Points
The file is an optional data-enrichment step in `main.c` between memory/video setup and the protected-mode jump. Its output becomes part of the x86 boot parameter block consumed by the decompressed kernel.

## Risks
BIOS disk calls are notoriously inconsistent, and the code already accounts for missing heap support and absent sector-size information. Because results are packed into fixed boot-param buffers, the probe stops at protocol limits rather than dynamically expanding.

## Test/Build Signals
Build signal is configuration-gated compilation under `CONFIG_EDD`. Runtime signal is populated EDD and MBR-signature data in `boot_params` on firmware that supports the relevant BIOS calls.

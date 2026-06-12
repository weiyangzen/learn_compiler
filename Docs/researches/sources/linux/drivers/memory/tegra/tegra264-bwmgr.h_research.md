# Research: sources/linux/drivers/memory/tegra/tegra264-bwmgr.h

## Purpose
This header defines Tegra264 BPMP bandwidth-manager client IDs used by the Tegra264 memory-controller interconnect implementation. It translates MC clients into firmware-facing bandwidth-manager IDs.

## Important APIs and Data Structures
- The file contains numeric `#define` constants only.
- IDs cover the primary ICC node, debug, CPU clusters, CACTMON, display, VI, audio, GPU, Ethernet, PCIe, SDMMC, video engines, USB, security/crypto, ISP, RCE, PVA, and NVPMODEL clients.
- The values are used as `bpmp_id` fields in Tegra264 MC client descriptors.

## Control Flow
There is no executable control flow. Tegra264 ICC callbacks read these constants from `struct tegra_mc_client` entries and place them in BPMP bandwidth-manager MRQ payloads.

## Dependencies
- The header has only an include guard and does not include other files.
- Semantically depends on BPMP firmware using the same client-number contract.

## Integration Points
- `tegra264.c` includes this header and assigns these IDs to MC client table entries.
- BPMP firmware receives these IDs through `MRQ_BWMGR_INT` requests.
- Interconnect consumers indirectly depend on these values when voting bandwidth for a Tegra264 memory client.

## Risks
- Any mismatch with firmware numbering causes bandwidth votes to affect the wrong hardware client.
- Adding a new MC client in `tegra264.c` requires selecting a correct ID from this header or extending it in sync with firmware.
- The numeric namespace starts at 1 and has no compile-time validation against firmware ABI headers in this file.

## Test and Build Signals
- Build signal is successful compilation of `tegra264.c`.
- Runtime signal is successful BPMP bandwidth-manager transfer for representative clients without firmware errors.
- Integration testing should verify bandwidth votes for display, CPU, GPU, PCIe, and multimedia clients produce expected EMC/MC behavior.

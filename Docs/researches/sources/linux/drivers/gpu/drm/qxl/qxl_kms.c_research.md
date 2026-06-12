# Research: sources/linux/drivers/gpu/drm/qxl/qxl_kms.c

## Purpose
This file initializes and tears down the QXL device-level KMS and memory-management state beneath the DRM PCI driver. It maps PCI resources, validates the ROM, creates TTM memory managers, maps the RAM header, creates rings, initializes IDRs and locks, resets the virtual device, initializes IRQs, and sets up memslots.

## Important APIs/data structures
- `qxl_check_device()` validates ROM magic and extracts VRAM sizing.
- `setup_slot()` and `setup_hw_slot()` configure `struct qxl_memslot` and publish it to the host.
- `qxl_reinit_memslots()` replays memslot setup after resume.
- `qxl_device_init()` is the main initialization entry point.
- `qxl_device_fini()` releases current release BOs, waits for host releases, evicts memory, finalizes GEM/TTM, frees rings and mappings, and unmaps ROM/RAM.

## Control flow
Initialization sets mutexes, initializes GEM, records PCI resource bases, creates write-combined I/O mappings for VRAM and surface RAM, maps ROM, checks the device, initializes BO/TTM, maps the RAM header, creates command/cursor/release rings, initializes IDRs and locks, resets the device, installs IRQs, configures main and surface memslots, and initializes garbage collection work.

## Dependencies
The file depends on PCI BAR layout, I/O mappings, QXL protocol ROM/RAM structures, TTM initialization through BO helpers, ring creation from `qxl_cmd.c`, IRQ setup, regslot I/O commands, and GEM initialization.

## Integration points
`qxl_drv.c` calls `qxl_device_init()` during probe and `qxl_device_fini()` during DRM release. PM resume calls `qxl_reinit_memslots()`. Command, display, and memory code rely on the rings and memslots initialized here.

## Risks
Initialization has many staged resources and cleanup labels, so ordering must remain precise. Surface BAR selection falls back from BAR 4 to BAR 1 if the 64-bit surface BAR is absent or mapping fails. Finalization waits only up to `HZ` for release count to drop to zero before flushing garbage collection.

## Test/build signals
Runtime logs show ROM version, memory sizes, ring creation success, IRQ init success, and memslot setup. Probe failure at any stage should unwind mappings, rings, and TTM state without leaks.

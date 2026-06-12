# Research: sources/linux/drivers/gpu/drm/xe/xe_mmio.c

## Purpose
`xe_mmio.c` maps the device MMIO BAR, initializes per-tile MMIO views, and provides typed register read/write, read-modify-write, wait, and SR-IOV VF-view helpers.

## Important APIs/Data Structures
The file operates on `struct xe_mmio` from `xe_mmio_types.h`. Public APIs include `xe_mmio_probe_early()`, `xe_mmio_probe_tiles()`, `xe_mmio_init()`, `xe_mmio_read8()`, `xe_mmio_write8()`, `xe_mmio_read16()`, `xe_mmio_write32()`, `xe_mmio_read32()`, `xe_mmio_rmw32()`, `xe_mmio_write32_and_verify()`, `xe_mmio_in_range()`, `xe_mmio_read64_2x32()`, `xe_mmio_wait32()`, `xe_mmio_wait32_not()`, and optional `xe_mmio_init_vf_view()`.

## Control Flow
Early probe maps the whole `GTTMMADR_BAR`, initializes the root tile register range, and registers a devm cleanup action. Tile probing either sets up a single tile or partitions the MMIO BAR into tile views. Register reads adjust addresses below `adj_limit`, apply a workaround flush before reads when required, perform normal or SR-IOV mediated access, and trace each operation. Wait helpers poll with exponential backoff until a masked value matches or stops matching.

## Dependencies
This file depends on Linux PCI and IO accessors, DRM managed cleanup and warnings, Xe BAR register definitions, Xe device/tile structures, SR-IOV helpers, tracepoints, and workaround checks.

## Integration Points
Nearly every Xe hardware programming module uses these helpers for MMIO access. MOCS, OA, NVM, forcewake-managed register programming, and platform probe all rely on this layer. SR-IOV virtual-function code integrates through mediated read/write paths for non-VF registers.

## Risks
Incorrect tile MMIO sizing or offset adjustment can redirect register accesses. `xe_mmio_read64_2x32()` retries changing upper dwords but must not be used for registers with read side effects. Wait helpers can overshoot timeouts slightly in sleepable contexts. SR-IOV paths depend on correctly marking registers as VF-safe with `reg.vf`.

## Test/Build Signals
Build coverage should include `CONFIG_PCI_IOV` and non-IOV configurations. Runtime signals include register access tracepoints, warnings on unstable 64-bit reads, error injection on `xe_mmio_probe_early()`, and timeout returns from `xe_mmio_wait32*()`.

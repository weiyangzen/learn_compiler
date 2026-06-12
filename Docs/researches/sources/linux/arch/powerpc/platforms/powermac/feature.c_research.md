# Research: sources/linux/arch/powerpc/platforms/powermac/feature.c

## Purpose
This file is the central PowerMac feature-control layer. It identifies the motherboard and bridge chips, maps `mac-io` controllers, exposes `pmac_do_feature_call`, and implements board-specific enable, reset, sleep, wake, and GPIO operations for serial, IDE, GMAC, FireWire, Airport, modem, MPIC, CPU reset, and related platform cells.

## Important APIs and Data Structures
- `DEFINE_RAW_SPINLOCK(feature_lock)`: global serialization for shared feature/MMIO changes.
- `struct macio_chip macio_chips[MAX_MACIO_CHIPS]`: discovered `mac-io` instances, used across the platform.
- `macio_find(...)`: exported helper that walks parent pointers to associate a device-tree node with a `macio_chip`.
- `struct feature_table_entry` and `struct pmac_mb_def`: dispatch tables from `PMAC_FTR_*` selectors to board-specific handlers.
- `pmac_do_feature_call(...)`: top-level selector dispatcher used by the rest of the platform.
- `pmac_feature_init()`: early init sequence that probes UniNorth/U3/U4, discovers `mac-io`, identifies the motherboard, and applies initial power state.
- Additional exported integration hooks: `pmac_set_early_video_resume`, AGP suspend/resume registration helpers, and `pmac_get_uninorth_variant`.

## Control Flow
Initialization starts with `probe_uninorth`, then `probe_macios`, then `probe_motherboard`, and finally `set_initial_features`. `probe_motherboard` selects a `pmac_mb_def` by device-tree `model` or compatibility and falls back to `mac-io` type-based defaults. Runtime calls enter `pmac_do_feature_call`, which searches the selected motherboard feature table first and the generic table second, then invokes the matched handler with `(node, param, value)`. Sleep-related handlers save and restore DBDMA state, quiesce chipsets, and coordinate with pfunc/I2C hooks. Several helpers also pre-enable devices before PCI probing and power them back down afterward.

## Dependencies
- Open Firmware APIs for node discovery, properties, compatibility checks, and addresses.
- PowerMac bridge and controller headers such as `ohare.h`, `heathrow.h`, `keylargo.h`, and `uninorth.h`.
- PMU/ADB, PCI, DBDMA, and low-I2C helpers.
- Global state shared with other PowerMac files: `uninorth_node`, `uninorth_base`, `k2_skiplist`, `powersave_nap`, and `macio_chips`.

## Integration Points
- `setup.c` calls `pmac_feature_init()` during machine init.
- `pci.c`, `pic.c`, and device drivers use `pmac_call_feature(...)` selectors to power cells up or down and to enable MPIC/GMAC/FireWire during enumeration.
- `pfunc_base.c` and `low_i2c.c` rely on the discovered `macio_chips` and UniNorth mappings set up here.
- Sleep/resume flows interact with early video resume and AGP suspend/resume hooks exported by this file.

## Risks
- The file contains large tables of board-specific magic values and timing-sensitive sequences; unsupported machines often fall through to heuristic defaults.
- Locking is intentionally coarse and comments note TODOs such as refcounting clocks and splitting the file.
- Incorrect early power state can hide devices from PCI probe or leave buses powered when later code assumes they are quiesced.
- Several paths are architecture-conditional and differ sharply between 32-bit and 64-bit PowerMacs.

## Test/Build Signals
- Strong compile-time branching on `CONFIG_PPC64`, `CONFIG_PPC_BOOK3S_32`, `CONFIG_ADB_PMU`, and power-management options.
- Good runtime signals are successful motherboard identification, expected `mac-io` discovery logs, stable PCI enumeration, and successful sleep/wake on Core99/G5 families.
- The file exports multiple symbols, so link/build regressions will surface quickly if interfaces drift.

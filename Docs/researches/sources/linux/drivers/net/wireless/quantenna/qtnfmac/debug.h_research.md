# Research: sources/linux/drivers/net/wireless/quantenna/qtnfmac/debug.h

## Purpose
This header provides the conditional debugfs interface for qtnfmac. It gives callers a stable API regardless of whether kernel debugfs support is enabled.

## Important APIs/Data Structures
The public functions are `qtnf_debugfs_init`, `qtnf_debugfs_remove`, and `qtnf_debugfs_add_entry`. With `CONFIG_DEBUG_FS` enabled they are implemented in `debug.c`; otherwise this header supplies empty inline stubs. `qtnf_debugfs_add_entry` accepts a seq_file callback and attaches it to a bus-owned debugfs directory.

## Control Flow
There is no runtime control flow in the enabled case beyond declarations. In the disabled case, calls compile away through static inline empty functions. This lets bus code unconditionally call debugfs helpers during probe, firmware boot, and remove.

## Dependencies
The header includes `linux/debugfs.h`, `core.h`, and `bus.h`. It depends on `struct qtnf_bus` and `struct seq_file` visibility. The enabled implementation additionally depends on the module-level debugfs directory provided by core.

## Integration Points
PCIe generic and chip-specific files use this API to expose bringup and data-path counters. `core.c` creates and removes the top-level directory that the enabled implementation nests under. Because the disabled implementation is a no-op, integration code does not need `#ifdef CONFIG_DEBUG_FS` around each diagnostic registration.

## Risks
The primary risk is assuming diagnostics always exist. Production kernels often disable debugfs, so troubleshooting paths must not rely on these files for correctness. Callbacks registered through this API must remain valid while the debugfs entry exists. Header inclusion of `core.h` and `bus.h` also makes this small API part of the broader qtnfmac compile dependency graph.

## Test/Build Signals
Build with and without `CONFIG_DEBUG_FS` to validate both declaration and stub paths. Runtime checks with debugfs enabled should confirm per-bus directories and entries are created after firmware boot and removed on PCIe device removal.

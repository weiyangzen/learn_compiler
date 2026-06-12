# Research: sources/linux/arch/powerpc/platforms/powernv/vas-debug.c

## Purpose
This file provides debugfs visibility into PowerNV VAS instances and windows. It creates per-instance and per-window directories and exports lightweight textual views of window identity and HV window context registers.

## Important APIs/Data Structures
- `vas_init_dbgdir()` lazily creates the global `debugfs/vas` root.
- `vas_instance_init_dbgdir()` creates a `v<vas_id>` directory for a VAS instance.
- `vas_window_init_dbgdir()` creates a `w<winid>` directory for a window and installs `info` and `hvwc` files.
- `vas_window_free_dbgdir()` tears down window debugfs entries.
- `info_show()` and `hvwc_show()` are the two main seq-file renderers.

## Control Flow
The code is demand-driven rather than initcall-driven. When a VAS instance is initialized, `vas_instance_init_dbgdir()` ensures the top-level root exists, allocates a short name, and creates an instance directory. When a window is allocated, `vas_window_init_dbgdir()` allocates a window name, creates a child directory, and adds two read-only files.

Reading `info` reports the coprocessor type, send/receive role, and owning PID. Reading `hvwc` prints a curated list of HV window context registers by repeatedly calling `read_hvwc_reg()`. Both readers take `vas_mutex` and first verify that `hvwc_map` is still present, so they tolerate a concurrent close that already unmapped the window.

## Dependencies
- Debugfs and seq-file infrastructure.
- Internal VAS helpers and register-name macros from `vas.h`.
- The global `vas_mutex` for lifetime serialization.

## Integration Points
- Called from `vas.c` when a VAS instance is discovered.
- Called from `vas-window.c` on window allocation and free.
- Provides an inspection surface that matches the internal VAS object hierarchy.

## Risks
- The file uses a global mutex for debugfs reads and window-unmap synchronization, which is simple but broad.
- Debug output is only as reliable as the live `hvwc_map`; closed windows simply appear blank rather than retaining a snapshot.
- Name allocation failures silently skip debugfs setup for that object.

## Test/Build Signals
- Observable output is under debugfs, typically `/sys/kernel/debug/vas/`.
- No initcall means the feature exists only when instances and windows are actually created.
- The presence of `DEFINE_SHOW_ATTRIBUTE` readers indicates standard kernel debugfs seq-file behavior.

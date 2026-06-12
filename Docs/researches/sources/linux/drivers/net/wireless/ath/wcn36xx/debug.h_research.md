# Research: sources/linux/drivers/net/wireless/ath/wcn36xx/debug.h

## Purpose
`debug.h` declares wcn36xx debugfs state and init/exit hooks, while providing empty stubs when debugfs support is not compiled.

## Important APIs and Data Structures
It defines `WCN36xx_MAX_DUMP_ARGS`, `struct wcn36xx_dfs_file`, `struct wcn36xx_dfs_entry`, `wcn36xx_debugfs_init()`, and `wcn36xx_debugfs_exit()` under `CONFIG_WCN36XX_DEBUGFS`. Without that config, the two functions are static inline no-ops.

## Control Flow
There is no runtime control flow beyond compile-time selection of real declarations versus no-op stubs.

## Dependencies
The header includes Linux kernel basics and references `struct dentry` and `struct wcn36xx` from surrounding kernel/driver headers. It is paired with `debug.c`.

## Integration Points
The main wcn36xx driver can call debugfs init/exit unconditionally because the header hides configuration differences. `debug.c` populates the `struct wcn36xx_dfs_entry` fields declared here.

## Risks
The mixed-case macro `WCN36xx_MAX_DUMP_ARGS` must match users exactly. If `struct wcn36xx` embeds `struct wcn36xx_dfs_entry`, that embedding must be guarded consistently with `CONFIG_WCN36XX_DEBUGFS` or builds can diverge.

## Test and Build Signals
Build with debugfs on and off. With debugfs off, callers should inline away without unresolved symbols; with debugfs on, `debug.c` should provide the real functions and structure fields should match debugfs file creation.

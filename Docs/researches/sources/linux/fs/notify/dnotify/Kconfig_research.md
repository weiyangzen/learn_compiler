# Research: sources/linux/fs/notify/dnotify/Kconfig

## Purpose
This Kconfig file exposes legacy dnotify support, a directory-based per-file-descriptor notification mechanism that reports events to user space with signals.

## Important APIs/Data Structures
It defines `config DNOTIFY` as a bool, selects `FSNOTIFY`, defaults to `y`, and provides help text warning that alternatives exist while preserving compatibility.

## Control Flow
When enabled, `DNOTIFY` selects the shared fsnotify core. Its default `y` keeps legacy support available unless explicitly disabled.

## Dependencies
It depends on Kconfig and the top-level `FSNOTIFY` symbol. There are no explicit architecture or subsystem dependencies in this file.

## Integration Points
`CONFIG_DNOTIFY` drives `fs/notify/dnotify/Makefile`, which builds `dnotify.o`. Selecting `FSNOTIFY` ensures the shared backend infrastructure is present.

## Risks
Default-on legacy code increases build surface. If `FSNOTIFY` selection changed, `dnotify.o` would lack required fsnotify symbols.

## Test/Build Signals
Configuration tests should verify default enablement, manual disablement, and that enabling dnotify selects and builds fsnotify core support.

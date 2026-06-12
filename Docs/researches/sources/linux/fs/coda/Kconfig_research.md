# Research: sources/linux/fs/coda/Kconfig

## Purpose
This Kconfig entry exposes Coda filesystem client support as `CONFIG_CODA_FS`, allowing it to be built in, built as module `coda`, or omitted.

## Important APIs/Data Structures
- `config CODA_FS` is a tristate option named "Coda file system support (advanced network fs)".
- `depends on INET` requires networking support.
- The help text documents Coda as a client-side network filesystem with disconnected operation, replication, authentication/encryption model, persistent caches, and write-back caching.

## Control Flow
Kernel configuration selects `CODA_FS` only when `INET` is enabled. The value feeds the Coda Makefile through `obj-$(CONFIG_CODA_FS)`, which decides whether Coda objects are linked into the kernel or module.

## Dependencies
The direct dependency is `INET`. Operationally, the help text also states that user-level Coda client/server code is required; the kernel option only builds the client filesystem support.

## Integration Points
The option controls compilation of the Coda filesystem sources in `sources/linux/fs/coda/Makefile`. When built as a module, the module name is `coda`.

## Risks
Enabling the kernel option alone is insufficient for a usable deployment because Venus and other user-level components are needed. The feature is marked advanced, so accidental inclusion can expose an uncommon network filesystem surface.

## Test/Build Signals
Build matrix checks should cover `CONFIG_CODA_FS=n`, `m`, and `y` with `INET=y`, and ensure the option is unavailable when `INET=n`. Module builds should produce `coda.ko`.

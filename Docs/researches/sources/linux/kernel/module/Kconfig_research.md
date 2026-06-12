# Research: sources/linux/kernel/module/Kconfig

## Purpose
This Kconfig file defines the feature matrix for loadable kernel modules, including module loading/unloading, versioning, signatures, compression, duplicate autoload debugging, namespace enforcement policy, and module address lookup acceleration.

## Important APIs/Data Structures
The file defines configuration symbols rather than C APIs. Central symbols include `MODULES`, `MODULE_DEBUGFS`, `MODULE_STATS`, `MODULE_DEBUG_AUTOLOAD_DUPS`, `MODULE_FORCE_LOAD`, `MODULE_UNLOAD`, `MODVERSIONS`, `MODULE_SIG`, `MODULE_COMPRESS`, `MODULE_DECOMPRESS`, `MODULE_ALLOW_MISSING_NAMESPACE_IMPORTS`, `MODPROBE_PATH`, `TRIM_UNUSED_KSYMS`, and `MODULES_TREE_LOOKUP`.

## Control Flow
Configuration is nested under `menuconfig MODULES`. Debug options are gated by `MODULE_DEBUG`; versioning choices are gated by `MODVERSIONS`; signing hash choices are gated by `MODULE_SIG || IMA_APPRAISE_MODSIG`; compression type and in-kernel decompression are gated by `MODULE_COMPRESS`. Default and dependency clauses select support libraries such as `EXECMEM`, crypto hashes, decompressor backends, and debugfs support.

## Dependencies
The file depends on broader kernel config symbols such as `DEBUG_FS`, `MODULE_UNLOAD`, `DEBUG_INFO`, `LTO`, `X86`, `PAHOLE_VERSION`, `CRYPTO_*`, `ZLIB_INFLATE`, `XZ_DEC`, `ZSTD_DECOMPRESS`, `PERF_EVENTS`, `TRACING`, and `CFI`.

## Integration Points
The symbols drive conditional compilation in `kernel/module/Makefile` and feature branches in the module loader sources. `CONFIG_MODPROBE_PATH` initializes `modprobe_path`; decompression choices select the implementation in `decompress.c`; signing choices enable `signing.c`; tree lookup enables `tree_lookup.c`.

## Risks
Misconfigured options can weaken policy, such as allowing forced loading or missing namespace imports. Signature settings affect lockdown behavior and build dependencies. Compression requires compatible userspace tooling unless in-kernel decompression is enabled.

## Test/Build Signals
Build output should include or omit module objects according to these symbols. Menu choices provide direct build-time validation through dependency resolution. Runtime signals include sysfs/debugfs/procfs surfaces only appearing when their corresponding configs are enabled.

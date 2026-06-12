# Research: sources/linux/drivers/base/firmware_loader/Kconfig

## Purpose
This `Kconfig` file defines the firmware loader feature matrix: core firmware loading, built-in firmware, sysfs fallback, compression, suspend-time caching, and user-initiated firmware upload support.

## Important APIs/Data Structures
The important interfaces here are configuration symbols rather than C APIs: `FW_LOADER`, `FW_LOADER_DEBUG`, `RUST_FW_LOADER_ABSTRACTIONS`, `EXTRA_FIRMWARE`, `FW_LOADER_USER_HELPER`, `FW_LOADER_USER_HELPER_FALLBACK`, `FW_LOADER_COMPRESS{,_XZ,_ZSTD}`, `FW_CACHE`, and `FW_UPLOAD`. Hidden symbols `FW_LOADER_PAGED_BUF` and `FW_LOADER_SYSFS` gate internal implementation pieces.

## Control Flow
Selection starts with `FW_LOADER`. Enabling user-helper fallback selects sysfs and paged-buffer support; enabling upload also selects those internals. Compression support adds xz or zstd decompression paths for filesystem fallback. `EXTRA_FIRMWARE` and `EXTRA_FIRMWARE_DIR` feed the build system for built-in firmware objects. `FW_CACHE` enables suspend/resume caching hooks in `main.c`.

## Dependencies
The menu pulls in dependencies from `DYNAMIC_DEBUG`, `RUST`, `PM_SLEEP`, `SYSCTL`, `XZ_DEC`, and `ZSTD_DECOMPRESS`. The descriptions also assume direct firmware loading from `/lib/firmware*` paths and optional fallback through userspace.

## Integration Points
The Makefiles in the same directory consume these symbols to choose object files. The C sources use `#ifdef CONFIG_*` around paged buffers, sysfs fallback, platform fallback, compression, caching, and firmware upload. User-visible operational behavior, especially sysfs fallback and upload, is almost entirely controlled here.

## Risks
Several options have non-obvious operational implications. `FW_LOADER_USER_HELPER` reintroduces a fallback path modern userspace may no longer support, `EXTRA_FIRMWARE` can affect licensing/distribution posture, and compression/upload options pull in extra parsers and state machines. Misconfigured combinations can produce code paths that exist but are never serviceable in the deployed userspace environment.

## Test/Build Signals
Build composition changes directly with these symbols, especially whether `firmware_class` is built and which helper objects join it. Runtime signals include availability of firmware sysfs fallback, `/proc/sys/kernel/firmware_config/*`, compressed firmware handling, suspend-time caching, and firmware upload attributes. The help text itself highlights expected filesystem paths and size impacts.

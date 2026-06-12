# Research: sources/linux/fs/exfat/Kconfig

## Purpose

This Kconfig fragment exposes exFAT filesystem support and its default filename charset option to kernel configuration. It lets exFAT be built in, built as the `exfat` module, or disabled.

## Important APIs/data structures

- `config EXFAT_FS` is a tristate option named "exFAT filesystem support".
- `EXFAT_FS` selects `BUFFER_HEAD`, `NLS`, and `LEGACY_DIRECT_IO`, which are required by the implementation files in this directory.
- `config EXFAT_DEFAULT_IOCHARSET` is a string option defaulting to `"utf8"` and depending on `EXFAT_FS`.

## Control flow

There is no runtime control flow. During configuration, enabling `EXFAT_FS` pulls in supporting kernel subsystems and makes the exFAT Makefile build rules active. `EXFAT_DEFAULT_IOCHARSET` supplies the default mount-time charset used unless the filesystem is mounted with an overriding `iocharset` option.

## Dependencies

The declared dependencies are implicit through `select`: buffer-head block I/O, native language support, and legacy direct I/O. The charset default feeds the mount-option and NLS code implemented elsewhere in the exFAT module.

## Integration points

`CONFIG_EXFAT_FS` is consumed by `sources/linux/fs/exfat/Makefile`. `CONFIG_EXFAT_DEFAULT_IOCHARSET` is consumed by the exFAT superblock/mount option path outside this work item and by filename conversion behavior in `nls.c`.

## Risks

Using `select` can force-enable lower-level symbols, so changes here affect build dependencies beyond exFAT. A bad default charset changes user-visible filename conversion and can alter lookup/create behavior. Disabling `EXFAT_FS` removes all runtime entry points from the build.

## Test/build signals

The primary build signal is whether `CONFIG_EXFAT_FS=y` or `m` causes `exfat.o` to build. Charset behavior should be tested with default mounts and with explicit `iocharset` overrides.

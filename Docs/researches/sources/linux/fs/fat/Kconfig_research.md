# Research: sources/linux/fs/fat/Kconfig

## Purpose

`Kconfig` defines the kernel configuration options for FAT-family filesystem support. It separates the shared FAT core from the MSDOS and VFAT filesystem front ends, configures default character conversion behavior, and provides a KUnit test option.

## Important APIs and Data Structures

- `config FAT_FS` is the shared tristate core selected by FAT-family filesystems. It selects `BUFFER_HEAD`, `NLS`, and `LEGACY_DIRECT_IO`.
- `config MSDOS_FS` is the legacy 8.3-name filesystem option and selects `FAT_FS`.
- `config VFAT_FS` is the long-filename FAT frontend and selects `FAT_FS`.
- `config FAT_DEFAULT_CODEPAGE` is an integer default codepage for FAT mounts, dependent on `FAT_FS`.
- `config FAT_DEFAULT_IOCHARSET` is the default I/O charset string for VFAT mounts.
- `config FAT_DEFAULT_UTF8` enables the UTF-8 mount option by default for VFAT.
- `config FAT_KUNIT_TEST` builds FAT KUnit tests when `KUNIT` and `FAT_FS` are available.

## Control Flow

Kconfig evaluation exposes user-visible `MSDOS_FS`, `VFAT_FS`, default charset/codepage, UTF-8 default, and KUnit test prompts. Selecting either `MSDOS_FS` or `VFAT_FS` automatically selects the shared `FAT_FS` core. `FAT_FS` itself is a tristate foundation option rather than a directly prompted filesystem frontend in this file. The resulting configuration symbols drive the object selection in the FAT Makefile.

## Dependencies

The FAT core depends on buffer-head support, native language support, and legacy direct I/O through `select` statements. Charset defaults depend on `FAT_FS` or `VFAT_FS`. FAT KUnit tests depend on both `KUNIT` and `FAT_FS`, with `KUNIT_ALL_TESTS` controlling default enablement.

## Integration Points

- `sources/linux/fs/fat/Makefile` maps `CONFIG_FAT_FS`, `CONFIG_VFAT_FS`, `CONFIG_MSDOS_FS`, and `CONFIG_FAT_KUNIT_TEST` to build objects.
- FAT mount option defaults in implementation files consume `FAT_DEFAULT_CODEPAGE`, `FAT_DEFAULT_IOCHARSET`, and `FAT_DEFAULT_UTF8`.
- Documentation references point users toward VFAT filesystem behavior and KUnit documentation.

## Risks

The core/frontend split means invalid built-in/module combinations must be avoided; the help text warns that module FAT core cannot support built-in frontends. Character-set defaults can affect filename interpretation and interoperability. Enabling UTF-8 by default can be incompatible with filesystems expecting other encodings. KUnit tests require the shared FAT core and should not be enabled without test infrastructure.

## Test and Build Signals

Build signals include expected object selection for `CONFIG_FAT_FS=m/y`, `CONFIG_MSDOS_FS=m/y`, `CONFIG_VFAT_FS=m/y`, and `CONFIG_FAT_KUNIT_TEST=m/y`. Runtime signals include mounting MSDOS and VFAT filesystems with default and overridden codepage/iocharset/utf8 options. Test signals include FAT KUnit test compilation and execution when `FAT_KUNIT_TEST` is enabled.

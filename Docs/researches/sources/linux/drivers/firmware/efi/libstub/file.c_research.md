# Research: sources/linux/drivers/firmware/efi/libstub/file.c

## Purpose

This file implements EFI-stub file loading from command-line options, mainly for `initrd=` and optional `dtb=` users. It locates files either through textual EFI device paths or the same simple filesystem volume as the kernel image, reads them safely, and concatenates multiple matches into one allocation.

## Important APIs/Data Structures

- `struct finfo` combines `efi_file_info_t` and a bounded UTF-16 filename buffer.
- `efi_open_file()` normalizes path separators, opens an EFI file protocol handle, and queries file size.
- `efi_open_volume()` opens the simple filesystem attached to the loaded image device handle.
- `find_file_option()` scans UTF-16 command lines for a given option prefix.
- `efi_open_device_path()` converts textual device paths and opens their target volume.
- `handle_cmdline_files()` is the exported loader for one option prefix, soft/hard allocation limits, and output address/size.

## Control Flow

`handle_cmdline_files()` applies the LoadOptions quirk, decides whether firmware LoadOptions or built-in `CONFIG_CMDLINE` should be scanned, and then loops over all matching option occurrences. For each file, it opens a device-path volume or kernel volume, grows the destination allocation if needed, copies any previous payload, reads the file in 1 MiB chunks on x86 unless `efi=nochunk`, and concatenates bytes into the output buffer. A second pass over built-in command line is used when command-line extension options are enabled.

## Dependencies

It depends on EFI simple filesystem, file, and device-path-from-text protocols; EFI allocation helpers; `efi_apply_loadoptions_quirk()`; string/memory helpers; and config options controlling command-line override/extend behavior.

## Integration Points

`efi_load_initrd_cmdline()` and DTB-loading code call this helper to resolve boot-time file payloads. The returned allocation is passed to config tables, FDT construction, or x86 boot parameters. It also interacts with firmware-specific file-read quirks through chunked reads and the `efi_nochunk` global set by option parsing.

## Risks

Path parsing is intentionally simple and bounded by `MAX_FILENAME_SIZE`, so overlong paths are truncated. Multiple file concatenation relies on reallocating and copying EFI pages correctly. Some firmware breaks chunked reads while other firmware needs them, making `efi=nochunk` an important compatibility knob. Device-path text conversion can expose paths outside the kernel volume when firmware supports it.

## Test/Build Signals

Build coverage comes from initrd/DTB EFI stub configurations. Runtime tests should cover no file option (`EFI_NOT_READY`), one and multiple `initrd=` entries, absolute and relative paths, EFI device-path syntax, `CONFIG_CMDLINE_EXTEND`, and `efi=nochunk` on x86 firmware with known read quirks.

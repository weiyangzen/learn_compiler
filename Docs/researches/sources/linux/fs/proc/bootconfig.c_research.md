# Research: sources/linux/fs/proc/bootconfig.c

## Purpose
`bootconfig.c` implements `/proc/bootconfig`, a proc file that exposes the parsed extra boot configuration in a stable text form. It also appends bootloader command-line parameters when extra options are present.

## Important APIs/Data Structures
The file defines `saved_boot_config`, `boot_config_proc_show()`, `copy_xbc_key_value_list()`, and `proc_boot_config_init()`. It uses `struct xbc_node`, bootconfig iteration helpers such as `xbc_for_each_key_value()` and `xbc_array_for_each_value()`, and proc helper `proc_create_single()`.

## Control Flow
During `fs_initcall`, `proc_boot_config_init()` first calls `copy_xbc_key_value_list(NULL, 0)` to compute the formatted length. If content exists, it allocates `saved_boot_config`, runs the formatter again into the allocated buffer, then registers `/proc/bootconfig`. Reads call `boot_config_proc_show()`, which emits the saved buffer if allocation and formatting succeeded.

## Dependencies
The implementation depends on bootconfig parsing state from `<linux/bootconfig.h>`, `boot_command_line`, `cmdline_has_extra_options()`, seq_file, procfs, and kernel allocation. It is built only when selected by `CONFIG_BOOT_CONFIG` in the proc Makefile.

## Integration Points
The file integrates early boot configuration data with procfs through `proc_create_single("bootconfig", ...)`. It shares command-line context with `cmdline.c` through global boot command-line state, but exposes a different formatted view focused on extra boot configuration.

## Risks
The formatter advances `dst` by the return value from `snprintf()` even in sizing mode, so size computation and bounded writes must remain consistent. Quoting values with either single or double quotes is simple but must preserve parseable output for values containing quotes. Allocation failure disables content rather than partially exposing malformed data.

## Test/Build Signals
Build signals require `CONFIG_BOOT_CONFIG`. Runtime signals include presence of `/proc/bootconfig`, correct formatting of scalar and array bootconfig values, correct empty-string output for keys without values, and optional appended bootloader parameter comments when extra command-line options exist.

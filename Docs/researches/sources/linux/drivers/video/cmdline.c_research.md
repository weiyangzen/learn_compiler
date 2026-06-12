# Research: sources/linux/drivers/video/cmdline.c

## Purpose
This file stores and retrieves `video=` kernel command-line options for DRM/fbdev display drivers. It supports both global video options and named options of the form `video=<name>:<options>`, plus an `ofonly` mode used by framebuffer code.

## Important APIs and Data Structures
The primary storage is `video_options[FB_MAX]` for named options, `video_option` for the global option, and `video_of_only` for restricting non-OF framebuffer users. Public APIs are `video_get_options()` and, when `CONFIG_FB_CORE` is enabled, `__video_get_options()`.

`__video_get_option_string()` performs the shared lookup. `video_setup()` is registered with `__setup("video=", ...)` and stores boot-time option strings.

## Control Flow
At boot, each `video=` argument is passed to `video_setup()`. Empty input is ignored. `video=ofonly` sets the global OF-only flag. Options containing a colon are stored in the first free named slot; options without a colon become the global option.

Drivers later call `video_get_options(name)`. If `name` is nonempty, the function scans all stored named options and returns the suffix after the last matching `name:` prefix; otherwise it returns the global option. `__video_get_options()` additionally reports whether a non-OF caller should be enabled when `video_of_only` is set.

## Dependencies
The file depends on `FB_MAX` from `<linux/fb.h>`, init setup handling, string helpers, and `<video/cmdline.h>`. Exported symbols make the API available to display drivers.

## Integration Points
This is a shared parser for display subsystem command-line consumers. It integrates with fbdev through `__video_get_options()` and with DRM/fbdev style connector or driver names through `video_get_options()`.

## Risks
Named option storage is capped at `FB_MAX`; extra named options are silently dropped when the array is full. If multiple named options match, the last stored match wins because lookup continues scanning. The strings point to boot command-line storage rather than copied memory, which is normal for `__setup` data but important for lifetime assumptions.

## Test and Build Signals
Build with and without `CONFIG_FB_CORE` to check exported API coverage. Runtime tests should cover global-only options, named options, duplicate names, unknown names falling back to global options, `video=ofonly`, and more than `FB_MAX` named options.

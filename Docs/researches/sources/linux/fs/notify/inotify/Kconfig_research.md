# Research: sources/linux/fs/notify/inotify/Kconfig

## Purpose
This Kconfig fragment exposes `CONFIG_INOTIFY_USER`, the userspace inotify feature switch.

## Important APIs/Data Structures
The single config symbol is `INOTIFY_USER`, a boolean defaulting to `y` and selecting `FSNOTIFY`. Its help text describes inotify as a file-descriptor-based file and directory monitoring API with poll/select support, one-shot support, and unmount notification.

## Control Flow
Kconfig selection determines whether the inotify user implementation is built. Selecting inotify also selects fsnotify core support.

## Dependencies
The option depends on the Kconfig system and the `FSNOTIFY` symbol. Documentation is referenced at `Documentation/filesystems/inotify.rst`.

## Integration Points
The matching Makefile compiles `inotify_fsnotify.o` and `inotify_user.o` when `CONFIG_INOTIFY_USER` is enabled. Source files use `#ifdef CONFIG_INOTIFY_USER` to expose fdinfo and accounting helpers.

## Risks
Because the option defaults to enabled, code paths remain widely built and ABI changes affect normal kernels. Disabling it must still leave fsnotify and fanotify build combinations valid.

## Test/Build Signals
Build tests should cover `CONFIG_INOTIFY_USER=y` and disabled configurations. Runtime tests for enabled builds include `inotify_init`, `inotify_add_watch`, readable events, poll readiness, one-shot watches, and unmount/ignored notifications.

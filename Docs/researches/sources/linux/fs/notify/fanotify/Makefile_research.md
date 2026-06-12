# Research: sources/linux/fs/notify/fanotify/Makefile

## Purpose
This Makefile builds fanotify kernel objects when fanotify is configured.

## Important APIs/Data Structures
The Kbuild rule is `obj-$(CONFIG_FANOTIFY) += fanotify.o fanotify_user.o`.

## Control Flow
When `CONFIG_FANOTIFY=y`, both the backend event-handling file and user API file are built.

## Dependencies
The objects depend on the fsnotify core and exportfs support selected by Kconfig. `fanotify.o` also depends on declarations and caches initialized from `fanotify_user.o`.

## Integration Points
This file links the internal event implementation (`fanotify.c`) with syscall/user-facing support (`fanotify_user.c`) into the fanotify subsystem.

## Risks
Building the two objects as a pair is required because `fanotify.c` references caches and ops exposed across the fanotify implementation. A partial build would produce unresolved symbols.

## Test/Build Signals
Build checks should confirm both objects compile and link with `CONFIG_FANOTIFY=y`, and neither is built when fanotify is disabled.

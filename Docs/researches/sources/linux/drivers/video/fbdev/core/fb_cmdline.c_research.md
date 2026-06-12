# Research: sources/linux/drivers/video/fbdev/core/fb_cmdline.c

## Purpose
This file preserves the fbdev `video=<name>:<options>` command-line API on top of the shared video command-line parser. It lets framebuffer drivers query whether they are enabled and retrieve their option string.

## Important APIs and Data Structures
The exported API is `fb_get_options(const char *name, char **option)`. It returns `0` when the named framebuffer is enabled and `1` when disabled or unavailable, and optionally allocates a copy of the option string for the caller.

## Control Flow
The function treats names beginning with `offb` as Open Firmware framebuffer queries, calls `__video_get_options()`, then treats an option string beginning with `off` as disabling the framebuffer. If requested, it duplicates the option string with `kstrdup()` or stores `NULL`.

## Dependencies
It depends on `video/cmdline.h`, string helpers, GFP allocation, and fbdev callers honoring the historical return convention where zero means enabled.

## Integration Points
Drivers such as `cirrusfb`, `clps711x-fb`, and `controlfb` call this during init/probe to parse driver-specific options or skip registration. Core fbdev builds it into `fb.o`.

## Risks
The return convention is inverted compared with many kernel helpers, so callers can easily mis-handle it. The caller owns the duplicated option string and must release it when appropriate. Prefix matching `off` means strings beginning with those characters disable the framebuffer.

## Test and Build Signals
Build signals include `fb_cmdline.o` in the core `fb.o` aggregate. Runtime signals include `video=<name>:off` disabling probe, driver-specific option strings being returned intact, and `offb` preserving OF-specific lookup behavior.

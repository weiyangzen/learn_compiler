# Research: sources/linux/net/wireless/debugfs.h

## Purpose
Provides the cfg80211 debugfs registration declaration with a no-op inline fallback when debugfs support is disabled.

## Important APIs/Data Structures
The only API is `cfg80211_debugfs_rdev_add(struct cfg80211_registered_device *rdev)`. When `CONFIG_CFG80211_DEBUGFS` is enabled, it is implemented in `debugfs.c`; otherwise this header supplies an empty inline function.

## Control Flow
There is no runtime control flow beyond conditional compilation. Callers can invoke `cfg80211_debugfs_rdev_add()` unconditionally, and the preprocessor selects real debugfs setup or a no-op.

## Dependencies
Depends on `CONFIG_CFG80211_DEBUGFS` and the private `struct cfg80211_registered_device` type from cfg80211 internals. It uses a standard include guard.

## Integration Points
Included by `core.c`, which calls `cfg80211_debugfs_rdev_add()` during `wiphy_register()` after creating the wiphy debugfs directory. It keeps core lifecycle code independent of whether debugfs is built.

## Risks
The fallback hides missing debugfs behavior by design; new debugfs setup APIs should keep the same conditional style if called from unconditional core paths. Any signature mismatch between declaration and implementation would break debugfs-enabled builds but not disabled builds.

## Test/Build Signals
Compile cfg80211 with `CONFIG_CFG80211_DEBUGFS=y` and with it disabled. The enabled build should link against `debugfs.c`; the disabled build should compile with the inline no-op and no debugfs object.

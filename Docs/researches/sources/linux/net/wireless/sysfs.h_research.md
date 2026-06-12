# Research: sources/linux/net/wireless/sysfs.h

## Purpose
`sysfs.h` declares the cfg80211 sysfs class interface shared by sysfs implementation and cfg80211 initialization code.

## Important APIs/Data Structures
- `int wiphy_sysfs_init(void);` registers the `ieee80211` class.
- `void wiphy_sysfs_exit(void);` unregisters the class.
- `extern struct class ieee80211_class;` exposes the class object for wiphy device setup.
- Include guards prevent duplicate declaration.

## Control Flow
- This header has no runtime control flow. It provides declarations consumed by code that initializes cfg80211 and registers wiphy devices.

## Dependencies
- Assumes `struct class` is declared by the including translation unit before use, normally via Linux device model headers in implementation or core files.

## Integration Points
- Implemented by `sysfs.c`.
- Used by cfg80211 core registration paths to attach wiphy devices to the `ieee80211` sysfs class and to initialize/tear down class support.

## Risks
- The header intentionally stays small; adding implementation details here would increase coupling between core cfg80211 code and sysfs internals.
- Consumers must include appropriate kernel device headers if they need the complete `struct class` type.

## Test/Build Signals
- Build failures would appear as missing declarations or class symbol mismatches between `sysfs.c` and cfg80211 core users.
- No direct tests are associated with this header.

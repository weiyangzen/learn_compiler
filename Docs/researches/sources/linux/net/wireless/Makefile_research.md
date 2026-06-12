# Research: sources/linux/net/wireless/Makefile

## Purpose
Composes the `cfg80211` module/built-in object and related wireless extension objects, and generates regulatory certificate C sources when configured.

## Important APIs/Data Structures
The build target `cfg80211.o` aggregates core wireless configuration objects. `cfg80211-y` lists mandatory components such as `core.o`, `sysfs.o`, `radiotap.o`, `util.o`, `reg.o`, `scan.o`, `nl80211.o`, `mlme.o`, `ibss.o`, `sme.o`, `chan.o`, `ethtool.o`, `mesh.o`, `ap.o`, `trace.o`, `ocb.o`, `michael-mic.o`, and `pmsr.o`. Conditional additions include `of.o`, `debugfs.o`, WEXT compatibility objects, `shipped-certs.o`, and `extra-certs.o`.

## Control Flow
Kbuild includes `cfg80211.o` when `CONFIG_CFG80211` is enabled. It always descends into `tests/`. It builds WEXT core/proc/private objects according to their symbols. Generated certificate source rules emit C arrays from `.hex` or `.x509` certificate files and list those generated sources in `clean-files`.

## Dependencies
Driven by Kconfig symbols from `net/wireless/Kconfig`. The trace object receives `-I$(src)` via `CFLAGS_trace.o`. Certificate generation depends on shell, `cat`, `od`, and `sed` during the kernel build.

## Integration Points
Determines which of the researched wireless files become part of `cfg80211.o`: `core.c`, `mlme.c`, `ibss.c`, `chan.c`, `ethtool.c`, `mesh.c`, `ap.c`, `michael-mic.c`, and optionally `debugfs.c`. It also wires WEXT compatibility into separate objects.

## Risks
Generated certificate rules must produce non-empty arrays; the extra cert rule explicitly checks for empty command substitution. Missing conditional objects can create unresolved references if C preprocessor guards and Kbuild symbols diverge. Always adding `tests/` means test build files may be traversed even when cfg80211 is modular or disabled.

## Test/Build Signals
Useful build checks include cfg80211 built-in and module builds, `CONFIG_CFG80211_DEBUGFS`, `CONFIG_CFG80211_WEXT`, `CONFIG_OF`, shipped regdb keys, extra regdb key directories, and `make clean` removal of generated certificate files.

# Research: sources/gcc/libstdc++-v3/src/c++20/tzdb.cc

## Purpose
This file is the libstdc++ runtime implementation of C++20 timezone database support in `<chrono>`. It loads `tzdata.zi` and `leapseconds`, owns the global `tzdb_list`, resolves zone names and links, detects the current zone on multiple platforms, and computes `sys_info` / `local_info` results for `time_zone`.

## Important APIs/Data Structures
- `tzdb_list::_Node` stores one `tzdb`, its parsed `Rule` set, and the linked-list pointers used by `get_tzdb_list()` and `reload_tzdb()`.
- `ZoneInfo` models one parsed `Zone` stanza entry, either already expanded into concrete `sys_info` data or still referencing a named rule set.
- `Rule` stores one daylight-saving transition rule with parsed month/day/time fields and computes its UTC activation time via `start_time`.
- `time_zone::_Impl` owns a zone’s transition records and a `weak_ptr` back to the owning `_Node`; it also carries the synchronization state for lazy rule expansion.
- Public entry points implemented here include `get_tzdb_list()`, `get_tzdb()`, `reload_tzdb()`, `remote_version()`, `locate_zone()`, `current_zone()`, `tzdb::locate_zone()`, `tzdb::current_zone()`, `time_zone::_M_get_sys_info()`, and `time_zone::_M_get_local_info()`.
- `__detail::__recent_leap_second_info` extends the header’s baked-in leap-second table with newer runtime data when available.

## Control Flow
- First access goes through `get_tzdb_list()` or `get_tzdb()`. If the singleton list head is null, `_S_init_tzdb()` tries `reload_tzdb()` and falls back to an ersatz database containing UTC/GMT aliases.
- `reload_tzdb()` opens `tzdata.zi`, reads the `# version` header, optionally short-circuits if the loaded version matches the current head, then parses each line as `Rule`, `Link`, or `Zone` data and sorts the resulting vectors before publishing a new head node.
- `time_zone::_M_get_sys_info()` first binary-searches the stored `ZoneInfo` vector. If it lands on a rule-based interval, it lazily expands that interval into one or more concrete `sys_info` records, patches them back into the vector, and returns the matching interval.
- `time_zone::_M_get_local_info()` derives local-time ambiguity or nonexistence by comparing the candidate interval with the adjacent interval around transitions.
- `tzdb::current_zone()` uses platform-specific probes: `/etc/localtime` symlinks and distro files on Unix-like systems, Windows registry/timezone APIs plus the generated Windows-to-IANA table on Windows, and `$TZ` on AIX.

## Dependencies
- Standard library dependencies include `<chrono>`, `<fstream>`, `<sstream>`, `<algorithm>`, `<atomic>`, `<memory>`, `<mutex>`, `<iomanip>`, and `<span>`.
- Platform branches depend on `readlink`/`unistd.h`, AIX `getenv`, and Windows headers such as `windows.h` and `psapi.h`.
- Windows zone detection includes the generated [windows_zones-map.h](/home/sansha-2/Github/learn_compiler/sources/gcc/libstdc++-v3/src/c++20/windows_zones-map.h).
- Runtime configuration is controlled by macros such as `_GLIBCXX_ZONEINFO_DIR`, `_GLIBCXX_STATIC_TZDATA`, `__GTHREADS`, `ATOMIC_POINTER_LOCK_FREE`, and `_GLIBCXX_HAVE_WINDOWS_H`.

## Integration Points
- This is the backing implementation for the public `<chrono>` timezone API exposed by libstdc++.
- The weak `__gnu_cxx::zoneinfo_dir_override` hook allows embedders or alternate runtimes to redirect where timezone files are loaded from.
- The file format parser is tightly coupled to `tzdata.zi` / `zic(8)` conventions and to the `leapseconds` file layout.
- `reload_tzdb()` publishes new snapshots without mutating existing nodes, so iterators and references into older database versions can stay valid while new snapshots are appended.

## Risks
- Concurrency is subtle: list-head publication, lazy rule expansion, and leap-second refresh all rely on carefully matched atomic and mutex behavior.
- The parser assumes line-level extraction throws on `failbit`; malformed or unexpected `tzdata.zi` syntax becomes runtime failure.
- `ZoneInfo` UNTIL parsing has an acknowledged gap for named-rule cases where DST save is unknown at parse time (`FIXME: PR 116110`).
- Current-zone detection is heuristic and platform-dependent, especially on systems that copy zone files instead of symlinking them.
- When timezone support is disabled at build time, the public entry points throw rather than degrading gracefully beyond the UTC/GMT fallback path.

## Test/Build Signals
- The file is compiled as part of the C++20 runtime and forces `_GLIBCXX_USE_CXX11_ABI 1`, which is an ABI-relevant implementation choice.
- It contains separate code paths for static embedded tzdata, filesystem-loaded tzdata, and fully disabled tzdb support.
- Assertions and comments indicate expected invariants around DST transitions, link-cycle detection, and lock-free availability, but the file itself contains no direct tests.

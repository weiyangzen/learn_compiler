# Research: sources/gcc/libstdc++-v3/scripts/gen_windows_zones_map.py

## Purpose
Generates the checked-in `src/c++20/windows_zones-map.h` data table used by libstdc++ chrono timezone support on Windows. It translates CLDR `windowsZones.xml` entries into a compact sorted array for `current_zone` lookups.

## Important APIs/data structures
- `xml.etree.ElementTree.parse` loads the CLDR XML input.
- `WindowsZoneMapEntry` stores `(windows, territory, iana)` and defines `__lt__` for sorting.
- `windows_zone_map: list[WindowsZoneMapEntry]` is the generated intermediate list.
- The emitted C++ structure is `windows_zone_map_entry` with `wstring_view` and `string_view` members.

## Control flow
- Validates one XML argument and prints a generated-file preamble to stdout.
- Walks `windowsZones/mapTimezones/mapZone`, taking only the first IANA zone when CLDR provides multiple names in a space-separated `type` attribute.
- Sorts entries by Windows name and territory so C++ can binary-search the array.
- Removes redundant territory mappings when they match the `001` fallback entry for the same Windows zone.
- Enforces an invariant required by `tzdb.cc`: the first entry for each Windows zone must use territory `001`, otherwise generation aborts.
- Emits the `static constexpr array<...>` initializer and a completion macro.

## Dependencies
- Python standard library only: `os`, `sys`, `xml.etree.ElementTree`.
- Relies on the CLDR `windowsZones.xml` structure and attribute names.

## Integration points
- Intended output path is `src/c++20/windows_zones-map.h`.
- `src/c++20/tzdb.cc` depends on the ordering and `001`-fallback assumptions documented in the script.
- The completion macro `_GLIBCXX_WINDOWS_ZONES_MAP_COMPLETE` is a handshake with the consuming C++ source.

## Risks
- Only the first IANA name from a multi-zone CLDR mapping is preserved, so upstream changes in ordering can alter fallback behavior.
- The script mutates the list while iterating over a slice copy; correct today, but easy to misunderstand when modifying.
- If CLDR ever stops emitting `001` first, generation fails by design.

## Test/build signals
- No listed makefile invokes the script automatically; it is a maintenance generator.
- Regeneration quality is validated indirectly by compiling chrono timezone code and exercising Windows timezone name resolution.

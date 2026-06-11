# Research: sources/libabigail/src/abg-config.cc

Source group: `group-004735-29d497b752a2`
Grouped report: `Docs/researches/groups/group-004735-29d497b752a2_research.md`

## `sources/libabigail/src/abg-config.cc`
Purpose: defines `abigail::config` defaults and exposes library/ABIXML version query functions.

- `config::config()` seeds serialization-related defaults from compile-time macros in `abg-version.h`: ABIXML major/minor, XML indent `2`, translation-unit suffixes `.bi` and `.abi`.
- API surface is small and stateful: getters/setters for format versions, XML indent, and TU/archive suffixes.
- `abigail_get_library_version(...)` and `abigail_get_abixml_version(...)` expose version metadata via exported C-linkage functions, but use `std::string&` parameters, so this is C ABI naming rather than C ABI compatibility.
- Dependencies are limited to internal/export macros plus version/config headers.
- Integration role: this is the central runtime source for format/version defaults later consumed by corpus initialization.
- Risks: no validation on setters; callers can install arbitrary version strings or indentation values. The `extern "C"` functions are only callable from C++ despite C linkage.
- Study notes: pair this with `abg-config.h`/`abg-version.h` to see how compile-time version macros feed runtime corpus serialization.

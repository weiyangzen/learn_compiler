# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/std_detect/src/detect/os/linux/cpuinfo.rs

## Purpose
This helper parses `/proc/cpuinfo` into a simple string-backed structure that Linux feature detectors can query by field name and token membership.

## Important APIs/Data Structures
- `CpuInfo { raw: String }`.
- `CpuInfo::new() -> Result<Self, io::Error>`.
- `CpuInfo::field(&self, field: &str) -> CpuInfoField`.
- `CpuInfoField(Option<&str>)` with `has`, `exists`, and `PartialEq<&str>`.
- Test fixtures covering x86, ARM/AArch64, and PowerPC-style cpuinfo layouts.

## Control Flow
`CpuInfo::new` reads the whole `/proc/cpuinfo` file into memory. `field` scans lines for a trimmed prefix match on the requested field name and returns the text after `": "`. `CpuInfoField::has` tokenizes the field value by spaces and checks for exact token matches, which detectors then use for feature names like `asimd`, `pmull`, or `altivec`.

## Dependencies
- `std::fs::File` and `std::io::Read`.
- Standard string processing only.

## Integration Points
Linux ARM, AArch64, and PowerPC detectors use this helper when auxv parsing is unavailable or insufficient. Tests in this file document the expected field formats each detector relies on.

## Risks
- `starts_with(field)` on trimmed lines can match ambiguous prefixes if the file format changed.
- The parser assumes `": "` separators and space-delimited feature tokens.
- It loads the entire file eagerly.

## Test/Build Signals
The test suite is extensive for a parser helper: it checks live dumps and multiple synthetic CPU descriptions, making this file one of the stronger build-signal sources in the subset.

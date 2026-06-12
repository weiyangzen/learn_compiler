# Research: sources/linux/tools/perf/arch/x86/util/header.c

## Purpose

`header.c` implements x86 CPUID string helpers for perf. It reads CPUID vendor, family, model, and stepping information, formats that information for perf headers/maps, and compares CPUID strings against map entries that may be regular expressions.

## Important APIs and Data Structures

Exported functions are:

- `get_cpuid_0(char *vendor, unsigned int *lvl)`, which fills a 12-character vendor string and maximum CPUID level.
- `get_cpuid(char *buffer, size_t sz, struct perf_cpu cpu)`, which formats `vendor,family,model,step`.
- `get_cpuid_str(struct perf_cpu cpu)`, which allocates and returns `vendor-family-model-stepping` with model and stepping in hexadecimal.
- `strcmp_cpuid_str(const char *mapcpuid, const char *id)`, which regex-matches a map CPUID pattern against an actual CPUID string.

The helper `__get_cpuid()` performs shared CPUID leaf 0/1 extraction and sentinel-checked formatting. `is_full_cpuid()` recognizes the full four-field dash-separated format.

## Control Flow

`get_cpuid_0()` calls `cpuid(0, 0, ...)` and assembles the vendor string from EBX, EDX, and ECX.

`__get_cpuid()` initializes family/model/step to `-1`, fills them from CPUID leaf 1 when available, applies x86 extended family/model rules, writes the formatted string with a trailing `$` sentinel, then removes the sentinel if it fit. Absence of the sentinel means the caller's buffer was too small and returns `ENOBUFS`.

`strcmp_cpuid_str()` first enforces that a full map CPUID pattern cannot match an incomplete CPUID string. It compiles `mapcpuid` as an extended regex, executes it, optionally ignores stepping when the map pattern is not full but the actual ID is full, and requires the match to cover the whole relevant string.

## Dependencies

The file depends on standard C allocation, string and regex APIs, perf debug logging, perf header declarations, and the inline `cpuid()` helper from `cpuid.h`. The `cpu` argument is marked unused in these implementations; the caller must handle affinity when CPU-local CPUID values are required.

## Integration Points

`get_cpuid()` is used by x86 AUX trace initialization to choose Intel-specific recording support. CPUID strings also integrate with perf header metadata and CPU map matching through `strcmp_cpuid_str()`.

`get_cpuid_str()` provides heap-allocated formatted IDs for callers that need a persistent string. The caller owns the returned allocation.

## Risks

The sentinel approach depends on `scnprintf()` behavior and assumes a format ending in `$`. Future format changes must preserve that contract. `get_cpuid_str()` checks for `< 0`, while `__get_cpuid()` returns positive `ENOBUFS`, so allocation callers need scrutiny if buffer size ever shrinks or format expands.

Regex matching is powerful but risky: invalid expressions produce logged info and no match, and partial matches are explicitly rejected. Full versus partial CPUID semantics can also surprise map authors because non-full map IDs ignore stepping when matching full actual IDs.

## Test/Build Signals

Build success confirms CPUID helper declarations and regex dependencies are available. Runtime signals include correct vendor/family/model/step strings, `ENOBUFS` for undersized buffers, valid regex map matches, rejection of incomplete IDs when a full CPUID is required, and useful debug/info output for invalid regex patterns.

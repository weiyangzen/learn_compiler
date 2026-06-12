# Research: sources/linux/tools/arch/x86/kcpuid/kcpuid.c

## Purpose
`kcpuid.c` implements a CPUID inspection tool. It gathers supported CPUID leaves/subleaves from the local CPU, optionally parses a CSV description file, and prints raw registers, feature flags, bit fields, and detailed descriptions.

## Important APIs/Data Structures
- `struct bits_desc`, `reg_desc`, `subleaf`, `cpuid_func`, and `cpuid_range` model decoded CPUID data and CSV annotations.
- `ranges[]` covers standard, extended, Transmeta, and Centaur/Zhaoxin CPUID ranges.
- `has_subleafs()` lists leaves with subleaf enumeration.
- `setup_cpuid_range()` captures CPUID outputs using `__cpuid_count()`.
- `parse_text()` and `parse_line()` attach CSV bit descriptions to captured leaves.
- `show_info()` drives raw or decoded output based on options.

## Control Flow
`main()` parses options, initializes all CPUID ranges, parses the CSV unless raw output was requested, and prints the selected view. Range setup first asks each range's base leaf for the maximum supported function, allocates storage, records leaf 0, and probes bounded subleafs. CSV parsing skips comments, filters rows not supported by the current CPU, and attaches bit descriptors to matching registers. Output either dumps raw registers, a specific leaf/subleaf, or all decoded features.

## Dependencies
- Uses libc, `getopt_long()`, `<cpuid.h>`, and GNU extensions such as `strcasestr`.
- Default CSV path is `/usr/share/misc/cpuid.csv`, with fallback to `./cpuid.csv`.
- Built by the adjacent Makefile with `-I../../../include`.

## Integration Points
- Ships with `cpuid.csv` installed by the Makefile.
- CPUID output can be used by developers validating kernel CPU feature definitions.
- The tool complements headers like `cpufeatures.h` but reads live CPU state directly.

## Risks
- CSV parsing uses fixed-size strings and assumes at most 32 descriptors per register.
- Subleaf probing is heuristic for some leaves and may miss future leaves if `has_subleafs()` is stale.
- Memory allocated for ranges and leaf arrays is not freed before process exit, which is acceptable for a short-lived CLI but relevant for reuse.
- Running on unusual hypervisors can expose nonstandard CPUID leaves or sparse subleaf behavior.

## Test/Build Signals
- `make -C sources/linux/tools/arch/x86/kcpuid` should compile cleanly.
- `./kcpuid -r` tests CPUID collection without CSV parsing.
- `./kcpuid -f cpuid.csv`, `./kcpuid -l 0x1`, and `./kcpuid -a -d` exercise CSV parsing and presentation paths.

# Research: sources/linux/arch/x86/kernel/cpu/microcode/intel-ucode-defs.h

## Purpose
This file is a large declarative table of Intel CPU identification entries. Each row describes a vendor/family/model/stepping/platform-mask combination and associates it with a `driver_data` value, effectively acting as a microcode compatibility/lookup catalog rather than executable logic.

## Important APIs/Data Structures
- Repeated `struct x86_cpu_id`-style initializers with:
  - `.vendor`, `.family`, `.model`, `.steppings`: CPU match criteria.
  - `.platform_mask`: platform ID bitmask used by Intel microcode matching.
  - `.driver_data`: per-entry metadata encoded as an integer.
  - `.flags = X86_CPU_ID_FLAG_ENTRY_VALID`: marks the row as populated.
- No functions or macros are defined locally; the file is pure data.

## Control Flow
There is no control flow inside this file. Its role is to be included or compiled into a larger table definition elsewhere so that other code can iterate over the CPU ID entries and match processors against supported microcode metadata.

## Dependencies
- Assumes `X86_CPU_ID_FLAG_ENTRY_VALID`, `X86_VENDOR_INTEL`, and the CPU-ID struct field names are already visible from the including translation unit.
- Has no direct includes or code-level references in the listed subset beyond using the same Intel microcode domain as `intel.c`.

## Integration Points
- Conceptually complements `intel.c`, which also matches firmware blobs by signature and platform ID.
- The file appears intended to be textually embedded in another Intel microcode or CPU-ID table definition outside the provided subset; within the listed files it stands alone as a data asset.

## Risks
- Because it is data-only, errors are mostly semantic: wrong stepping masks, platform masks, or `driver_data` values would misclassify CPUs silently.
- Large hand-maintained tables are prone to duplication and stale entries.
- Since there is no local logic, misuse is hard to detect without external consumers validating the intended mappings.

## Test/Build Signals
- Build signal: the file only compiles when included into code that provides the expected struct and macros.
- Maintenance signal: any table consumer that depends on ordered or unique matching must validate those properties externally.
- Runtime signal is indirect: failures would show up as incorrect CPU-to-metadata matching in whatever subsystem consumes the table, not from this file itself.

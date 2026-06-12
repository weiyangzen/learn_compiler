# Research: sources/linux/arch/x86/boot/cpuflags.h

## Purpose
Declares the compact CPU feature model used by setup-time probing and validation.

## Important APIs/Data Structures
- `struct cpu_features` stores detected family, model, and `flags[NCAPINTS]` feature words.
- Globals `cpu` and `cpu_vendor` expose the current probe results.
- Function declarations `has_eflag`, `get_cpuflags`, `cpuid_count`, and `has_cpuflag` define the setup-time CPU probe surface.

## Control Flow
The header itself has no runtime logic, but it standardizes the shape of CPU state across `cpuflags.c`, `cpucheck.c`, `cpu.c`, and TDX detection. A 64-bit build gets a trivial `has_eflag` stub because long mode already guarantees the capability that the 32-bit path must probe.

## Dependencies
Depends on architecture feature and flag headers for bit numbering. Implementations live in the neighboring setup sources.

## Integration Points
Acts as the shared contract for all setup code that reasons about CPU identity or features. It also gives non-validation users like `tdx.c` access to a CPUID helper without dragging in validation policy.

## Risks
If `NCAPINTS` or the feature-word layout changes without regenerating or updating dependent tables, callers will silently misinterpret bits. The header is intentionally minimal and does not encode ownership or lifetime beyond global variables.

## Test/Build Signals
Build signal is consistent structure and prototype use across setup objects. Runtime signal is indirect through correct feature gating and CPUID-based decisions elsewhere.

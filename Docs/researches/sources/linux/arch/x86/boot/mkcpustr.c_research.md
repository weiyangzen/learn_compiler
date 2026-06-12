# Research: sources/linux/arch/x86/boot/mkcpustr.c

## Purpose
Host-side generator for the compact CPU capability string table used by setup-time CPU diagnostics.

## Important APIs/Data Structures
- `main` emits C source text for a `static const char x86_cap_strs[]` table.
- It consumes `x86_cap_flags` from `capflags.c` and emits only the strings whose bits are present in `REQUIRED_MASK*`.

## Control Flow
The program prints a small C header, then iterates every feature word and bit position. For bits that have a capability string and are marked as required, it emits a compact encoded record containing word index, bit index, and the feature name. The final entry is forced unconditional so the array terminator is always emitted in a predictable form.

## Dependencies
Depends on host libc plus architecture feature headers and the included `capflags.c` table from the wider kernel source tree.

## Integration Points
Its output is consumed by `cpu.c` through `cpustr.h`, letting missing CPU features be printed as names instead of raw bit numbers.

## Risks
Because it is build-generated, the feature-string encoding must stay synchronized with both `cpu.c` decoding logic and the required-mask definitions. Any mismatch would degrade diagnostics rather than the underlying validation logic.

## Test/Build Signals
Build signal is successful generation of `cpustr.h` during the setup build. Runtime signal is readable feature names in unsupported-CPU error messages.

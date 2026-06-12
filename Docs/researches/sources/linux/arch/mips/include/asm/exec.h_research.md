# Research: sources/linux/arch/mips/include/asm/exec.h

## Purpose
Kevin D. Kissell, kevink@mips.org and Carsten Langgaard, carstenl@mips.com. It captures ABI rules that the loader, core-dump code, and toolchain-facing logic must agree on.

## Important APIs/Data Structures
Exported entry points include `arch_align_stack()`.

## Control Flow
The header itself does not own a full execution path; instead it declares entry points such as `arch_align_stack()`, and surrounding architecture code supplies the sequencing.

## Dependencies
Direct dependencies are kept minimal with local declarations and standard kernel types.

## Integration Points
ELF loading, compat handling, and core-dump code must stay consistent with these ABI definitions.

## Risks
Since implementations live elsewhere, declaration drift can cause subtle ABI or prototype mismatches.

## Test/Build Signals
The header is 17 lines long, which suggests how much low-level contract surface downstream builds need to parse. Compile failures in includers are the first signal for signature, type, or inline-logic regressions.

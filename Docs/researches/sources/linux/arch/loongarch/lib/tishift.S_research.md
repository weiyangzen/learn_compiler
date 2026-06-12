# Research: sources/linux/arch/loongarch/lib/tishift.S

## Purpose
This file implements compiler runtime helpers for 128-bit integer shifts on LoongArch: left shift, arithmetic right shift, and logical right shift.

## Important APIs/Data Structures
The exported symbols are `__ashlti3`, `__ashrti3`, and `__lshrti3`. They operate on 128-bit values represented across register pairs.

## Control Flow
Each helper computes cross-lane carry bits with a mix of shift, mask, and merge instructions, then handles shifts crossing the 64-bit lane boundary by testing bit 64 of the shift amount and choosing the correct upper/lower-lane composition.

## Dependencies
It depends on LoongArch shift and masking instructions plus the kernel export mechanism. The file is only built when `CONFIG_ARCH_SUPPORTS_INT128` is enabled.

## Integration Points
These symbols satisfy compiler-emitted helper calls when the toolchain lowers 128-bit shifts into libgcc-style runtime functions.

## Risks
Bit-exact helper correctness is essential because callers may be arbitrary compiler-generated code. The algorithms are compact and non-obvious, so maintenance risk is mainly accidental semantic breakage.

## Test/Build Signals
The main signal is successful linkage of any 128-bit arithmetic users. Functional validation requires correct results across shift ranges on signed and unsigned values.

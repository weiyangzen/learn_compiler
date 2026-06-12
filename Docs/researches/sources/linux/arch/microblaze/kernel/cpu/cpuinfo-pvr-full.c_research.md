# Research: sources/linux/arch/microblaze/kernel/cpu/cpuinfo-pvr-full.c

## Purpose
Overlays `struct cpuinfo` with values read from the full MicroBlaze processor version registers (PVRs), while comparing them against the device tree values already gathered.

## Important APIs/Data Structures
The main API is `set_cpuinfo_pvr_full(struct cpuinfo *ci, struct device_node *cpu)`. The local `struct pvr_s pvr` stores raw PVR words from `get_pvr()`. The `CI(c, p)` macro maps `struct cpuinfo` fields to `PVR_*` extractors.

## Control Flow
The function reads all PVR registers, verifies that `PVR_VERSION` produced a nonzero version code, then fills instruction capability bits, multiplier/FPU capability, exception masks, user PVR fields, MMU/endianness flags, cache geometry, bus/LMB/FSL counts, IRQ polarity, optimization mode, debug features, and FPGA family code. For several fields it compares the prior DTS-derived value and emits an error if they differ before replacing the field with the PVR result.

## Dependencies
Depends on `asm/pvr.h` bit extractors, `asm/cpuinfo.h`, and the previously allocated `cpuinfo` object.

## Integration Points
Called from `setup_cpuinfo()` after static DTS parsing, so later code such as cache setup and `/proc/cpuinfo` reads the PVR-refined values.

## Risks
If PVR hardware is broken, the function aborts early and leaves DTS values in place. DTS/PVR mismatch warnings indicate possible board description drift or unsupported core variants.

## Test/Build Signals
Runtime signals are the explicit mismatch `pr_err()` messages and the broken-PVR fallback message.

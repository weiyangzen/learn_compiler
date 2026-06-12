# Research: sources/linux/drivers/cpufreq/powernow-k8.h

## Purpose
- Defines the K8 driver's persistent state, firmware table layouts, MSR constants, and helper prototypes.
- Encodes the hardware contract for FID/VID control and legacy PSB parsing.

## Important APIs/Data Structures
- `struct powernow_k8_data`: per-policy/per-core-shared state.
- `struct psb_s` and `struct pst_s`: legacy BIOS table structures.
- Macros for `MSR_FIDVID_CTL`, `MSR_FIDVID_STATUS`, bit masks, FID/VID ranges, and `_PSS` control-field decoding.
- Prototypes for the three transition phases and ACPI/PSB table population helpers.

## Control Flow
- The header itself has no runtime flow.
- Its constants drive nearly every branch in `powernow-k8.c`: capability checks, PSB validation, FID range handling, and `_PSS` field decoding.

## Dependencies
- Shared with `powernow-k8.c`, which provides the actual algorithmic implementation.
- Assumes x86 MSR semantics and the legacy AMD PSB table format documented by the BKDG.

## Integration Points
- Included only by the matching C driver.
- Serves as the static interface between firmware parsing, transition sequencing, and cpufreq table construction.

## Risks
- Several constraints are hardware-safety constraints rather than optional hints; incorrect edits here would invalidate transition validation.
- Legacy PSB definitions are especially risky because bad FID/VID combinations can crash hardware.

## Test/Build Signals
- Header-only file with no module registration.
- Successful integration is indirectly visible when `powernow-k8.c` can build, decode firmware, and reject invalid states consistently.

# Research: sources/linux/drivers/gpu/drm/i915/intel_cpu_info.c

## Purpose
This file isolates CPU-family matching used by i915 workarounds so Intel CPU names from `asm/intel-family.h` do not collide with i915 platform names. Its current exported behavior is matching the running x86 CPU against the G8 workaround CPU list.

## Important APIs/Data Structures
- `g8_cpu_ids[]` lists Alder Lake, Comet Lake, Kaby Lake, Raptor Lake, Rocket Lake, and related variants through `X86_MATCH_VFM()`.
- `intel_match_g8_cpu()` returns whether the current CPU matches that table.
- A non-x86 fallback implementation always returns false.

## Control Flow
On x86 builds, `intel_match_g8_cpu()` delegates to `x86_match_cpu(g8_cpu_ids)`. On non-x86 builds, the stub returns false, preserving buildability without x86 CPU-id dependencies.

## Dependencies
- `CONFIG_X86` controls inclusion of `asm/cpu_device_id.h` and `asm/intel-family.h`.
- `linux/types.h` is provided through the local header.
- Kernel CPU match-table infrastructure supplies `x86_match_cpu()`.

## Integration Points
- i915 workaround code can call `intel_match_g8_cpu()` without directly including x86 family headers.
- The helper bridges CPU-specific workaround logic with GPU driver platform logic.

## Risks
- The CPU list is manually curated; missing a CPU family can silently disable a workaround.
- False positives could apply a workaround on CPUs where it is not needed.
- Non-x86 builds intentionally never match, which is correct only if the workaround is x86-specific.

## Test/Build Signals
- Conditional compilation validates both x86 and non-x86 paths.
- The terminating empty match-table entry is required for `x86_match_cpu()`.

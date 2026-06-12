# Research: sources/linux/arch/arm64/kernel/kaslr.c

## Purpose
Tracks whether arm64 kernel address-space layout randomization is effectively enabled at runtime.

## Important APIs/Data Structures
The public pieces are `kaslr_init()`, the early-param stub `parse_nokaslr()`, and the exported state flag `__kaslr_is_enabled`.

## Control Flow
`kaslr_init()` first checks for command-line disablement, then inspects `kaslr_offset()`. Offsets smaller than `MIN_KIMG_ALIGN` are treated as evidence that no usable seed was provided, so the file only marks KASLR enabled when both checks pass.

## Dependencies
Depends on early CPU-feature command-line handling and the arm64 memory layout helpers that compute the runtime KASLR offset. It is build-time coupled to relocation/randomize-base support elsewhere, but this file only reports the result.

## Integration Points
Runs during early init so other arm64 code can query whether randomization succeeded and log a user-visible reason when it did not.

## Risks
The file itself is simple; the main risk is that it encodes policy based on the meaning of `kaslr_offset()`. If upstream startup semantics change, the “offset < alignment means no seed” rule would need to stay synchronized.

## Test/Build Signals
Logs clear runtime messages: disabled by command line, disabled for lack of seed, or enabled.

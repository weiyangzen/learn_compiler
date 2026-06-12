# Research: sources/linux/drivers/gpu/drm/nouveau/nvif/Kbuild

## Purpose
Defines the NVIF client-side object list built into the Nouveau driver.

## Important APIs/data structures
The `nvif-y` variable aggregates object, client, display, memory/MMU/VMM, event, FIFO, timer, channel-class, and usermode-class object files.

## Control flow
Kbuild includes this fragment from the Nouveau build and appends each listed `.o` to the final module/object link. Channel and usermode classes are grouped by comments but still contribute to the same `nvif-y` target.

## Dependencies
Depends on each listed source file compiling against NVIF headers and on the parent Nouveau Kbuild including this fragment in the correct directory context.

## Integration points
Connects the thin NVIF client wrappers to the rest of Nouveau. Missing entries here make otherwise valid source files unavailable to callers at link time.

## Risks
Adding a new NVIF source without updating this file causes unresolved symbols. Removing an entry while headers still expose its symbols breaks module linkage. Ordering is not strongly semantic here but duplicate entries should be avoided.

## Test/build signals
`make drivers/gpu/drm/nouveau/` or full kernel builds verify object inclusion. Linker unresolved-symbol errors are the primary signal for drift.

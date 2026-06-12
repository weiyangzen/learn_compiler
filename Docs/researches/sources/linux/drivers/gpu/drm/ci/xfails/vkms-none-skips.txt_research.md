# Research: sources/linux/drivers/gpu/drm/ci/xfails/vkms-none-skips.txt

## Purpose

This file is an IGT skip list for VKMS CI runs without special hardware configuration. It removes tests known to hang, panic, target non-VKMS drivers, or depend on Intel/DisplayPort-specific behavior from the VKMS test workload.

## Important APIs/Data Structures

The file is data rather than C code. Its meaningful entries are IGT test-name patterns such as `kms_invalid_mode@int-max-clock`, `kms_cursor_crc.*`, cursor edge-walk subtests, driver-family regexes like `^amdgpu.*`, `^msm.*`, and `nouveau_.*`, Intel-specific prefixes such as `gem_.*`, `i915_.*`, `xe_.*`, plus specific `kms_display_modes` cases.

Comment blocks preserve failure context, including VKMS `vkms_vblank_simulate` timer overruns, CRC buffer overflow, and multiple `compose_active_planes` kernel Oops traces in `vkms_composer_worker`.

## Control Flow

There is no runtime control flow in the file itself. CI tooling reads the list and suppresses matching IGT tests before or during the VKMS job. The file is organized as rationale comments followed by active skip patterns; commented-out test names and stack traces document prior failures without adding extra skip rules.

## Dependencies

The file depends on the surrounding DRM CI convention for xfail/skip text files and on IGT test naming remaining stable. The active patterns assume regex-like matching semantics and therefore depend on the CI harness treating anchors and wildcards consistently.

## Integration Points

The direct integration point is the VKMS CI configuration that consumes `drivers/gpu/drm/ci/xfails` files. Indirectly it documents known interactions between IGT cursor/mode tests and VKMS internals, especially `vkms_composer_worker`, `compose_active_planes`, CRC collection, and virtual vblank simulation.

## Risks

Broad patterns such as `kms_cursor_crc.*`, `gem_.*`, and driver prefixes can hide newly fixed tests or unrelated regressions if the skip list is not revisited. Stack traces in comments can become stale as VKMS line numbers and function bodies change. Regex mistakes are high impact because a missing anchor or overly broad wildcard changes the CI test surface.

## Test/Build Signals

This file has no compile signal. The validation signal is CI behavior: skipped IGT tests should match the listed patterns, VKMS jobs should avoid the documented hangs and panics, and any future VKMS fixes should allow entries to be removed with a corresponding increase in executed tests.

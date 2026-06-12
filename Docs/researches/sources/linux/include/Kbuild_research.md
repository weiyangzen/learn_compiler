# Research: sources/linux/include/Kbuild

## Purpose
This Kbuild file adds a generated-header subdirectory to the kernel include build.

## Important APIs and Data Structures
- The single directive `obj-$(CONFIG_DRM_HEADER_TEST) += drm/` descends into `include/drm/` when DRM header tests are enabled.

## Control Flow
There is no runtime control flow. During Kbuild evaluation, enabling `CONFIG_DRM_HEADER_TEST` causes the `drm/` include subdirectory to participate in the build.

## Dependencies
The file depends on the `CONFIG_DRM_HEADER_TEST` configuration symbol and Kbuild directory traversal syntax.

## Integration Points
This integrates the top-level `include` Kbuild processing with DRM header-test infrastructure. It is unrelated to the XFS and zonefs runtime files in this work item except that it shares the same source tree.

## Risks
Because the file is only one directive, risk is limited to build coverage: removing or misspelling the line would prevent DRM header tests from running. Adding unrelated directories here could increase build scope unexpectedly.

## Test and Build Signals
Build signals are visible when `CONFIG_DRM_HEADER_TEST` is enabled and Kbuild enters `include/drm/`. Disabled configurations should ignore this entry.

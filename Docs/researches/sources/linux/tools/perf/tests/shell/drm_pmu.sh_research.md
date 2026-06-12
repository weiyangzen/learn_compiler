# Research: sources/linux/tools/perf/tests/shell/drm_pmu.sh

## Purpose
Tests DRM PMU events exposed by open DRM device file descriptors.

## Important APIs/Data Structures
Uses `/dev/dri/*`, character device major 226, `/proc/$$/fdinfo/<fd>`, associative array `device_fds`, `perf list --raw-dump drm-`, and `perf stat -e`.

## Control Flow
The script opens all DRM character devices to populate fdinfo stats. If none exist, it skips. For each raw DRM event from perf list, it runs `perf stat` on the current PID and checks the event name appears in output, then closes descriptors.

## Dependencies
Requires DRM devices, shell associative arrays, perf DRM PMU support, and permission to open device nodes.

## Integration Points
Validates DRM fdinfo-backed PMU events through perf stat.

## Risks
Systems without DRM devices skip. Some device permissions may block opening even if events exist.

## Test/Build Signals
Exit 2 when no DRM devices are found, 1 when an event is missing from stat output, 0 for pass.

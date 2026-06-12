# Research: sources/linux/drivers/gpu/drm/ci/static-checks.yml

## Purpose
This CI fragment defines the merge-request-only checkpatch static analysis job for DRM CI.

## Important APIs/Data Structures
- `check-patch` runs in the `static-checks` stage and extends the generic build plus x86_64 Debian build template.
- `CHECKPATCH_TYPES` enumerates the checkpatch categories considered job failures.
- The script is `drivers/gpu/drm/ci/check-patch.py`.

## Control Flow
For merge request pipelines, GitLab schedules `check-patch`, sets the configured checkpatch type list, and runs the Python wrapper. Other pipeline types do not get this job from this file.

## Dependencies
It depends on the build templates included by `gitlab-ci.yml`, the checkpatch script, kernel Git history, and merge request environment variables.

## Integration Points
The job complements device-tree checks and KUnit/hardware tests by catching commit and style issues before runtime testing.

## Risks
The rule only covers merge request events, so direct pushes and schedules skip this check. The type list is intentionally selective and does not represent full checkpatch coverage.

## Test/Build Signals
Signals are a scheduled `check-patch` job in MR pipelines, printed checkpatch findings, and nonzero job status when selected categories are detected.
